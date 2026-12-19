---
title: "Paperless-ngx Consumer Service Restart: Clear a Stuck Consume Queue"
description: "Restart the Paperless-ngx consumer safely, confirm the queue drains, and roll back cleanly if a document is left half-processed."
seo_title: "Paperless-ngx Consumer Restart: Clear a Stuck Consume Queue"
seo_description: "Restart the Paperless-ngx consumer safely, confirm the queue drains, and roll back cleanly if a document is left half-processed."
keywords:
  - "paperless ngx consumer service restart"
date: "2026-11-15T18:51:33+08:00"
publishDate: "2026-11-15T18:51:33+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

Documents sit in the consume folder, the task list shows a job that never finishes, and new uploads stop appearing in the document list. The most common root cause is a single worker process holding a file it cannot finish — usually a corrupt PDF, a permission problem on the media volume, or a stalled OCR step — which blocks the rest of the queue behind it. A **paperless ngx consumer service restart** clears that blocked worker, but only if you check what it was doing first; restarting blind tends to reproduce the same stall.

## Quick triage before you touch the service

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Task list shows a job "started" for hours with no progress | Worker stuck on OCR or a malformed PDF | `docker compose logs -f webserver` and the task detail page |
| Consume folder keeps filling, nothing moves to documents | Consumer container exited or is restarting in a loop | `docker compose ps` and `docker compose logs consumer` |
| Logs show `Permission denied` on `/usr/src/paperless/media` | Volume ownership mismatch after an image update | `ls -ln` on the host media directory |
| Documents import but OCR text is empty | Text layer never produced; consumer finished too early | Search the document, then check the OCR output |
| Restart appears to work, then stalls again on the same file | The offending file is still in the consume directory | List the consume folder contents with timestamps |

## Confirm the consumer is actually the problem

Work from the host, not from inside a container, so you keep the compose context. The service is usually named `consumer` in the official compose file, and the webserver is `webserver`.

```bash
cd /opt/paperless-ngx
docker compose ps
docker compose logs --tail=200 consumer
docker compose logs --tail=200 webserver | grep -i -E "consume|ocr|error|traceback"
```

Three signals matter. First, `docker compose ps` should show the consumer as `Up`; a status of `Restarting` or `Exited` means the process is dying on startup, which is a configuration or permission fault rather than a stuck job. Second, the consumer log should show a file being picked up and then either a completion line or a traceback. Third, the webserver log carries the task state that the UI reads, so a task stuck at `STARTED` with no matching consumer activity points to a worker that died mid-job.

If the consumer log ends mid-file with no error, the process was killed — often by the OOM killer on a small host. Check with `dmesg -T | grep -i -E "killed process|oom"`. If you see repeated kills, the fix is memory, not a restart.

Also confirm the file is reachable at all. A path mismatch between the host consume directory and the container mount looks identical to a stuck queue from the UI. The guide on [fixing a watched import volume](/guides/paperless-ngx-setup-paperless-ngx-file-path-not-found-1794659969-4/) covers that check in detail.

## Reproduce the stall on one file

Before restarting, isolate the file. Move everything else out of the consume directory to a holding folder on the same filesystem, then restart and watch a single document go through.

```bash
mkdir -p /opt/paperless-ngx/holding
find /opt/paperless-ngx/consume -maxdepth 1 -type f -newermt '-1 hour' -print
```

Move the newest file into the consume directory alone, then tail the consumer log while it processes. If that one file stalls, you have your culprit and you can set it aside rather than restarting the whole stack repeatedly. If it processes cleanly, the stall was transient and the queue should drain on its own after a restart.

For files that import but produce no searchable text, the failure is downstream of the consumer. See [diagnosing an empty OCR text layer](/guides/paperless-ngx-setup-paperless-ngx-ocr-empty-text-1794645797-5/) before assuming the queue is at fault.

## Restart the consumer safely

A restart is a stop and start of one service, not a full stack rebuild. Do not use `docker compose down -v`; the `-v` flag removes volumes and will take your data with it.

```bash
docker compose stop consumer
docker compose up -d consumer
docker compose logs -f consumer
```

If the consumer will not stop within about 30 seconds, it is holding a file handle. `docker compose kill consumer` sends a hard signal; use it only after the graceful stop has failed, and expect the in-flight document to be reprocessed from the start.

After the restart, watch for the queue to drain. A clean run shows each pending file logged once, a completion line per file, and the task list in the UI moving from `STARTED` to `SUCCESS`. Files that were mid-processing when you killed the worker will be picked up again — that is expected and safe, because Paperless-ngx writes the document record only after processing completes.

If the same file stalls the restarted consumer, remove it from the consume directory and process it separately. A truncated or password-protected PDF is the usual cause; the consumer will retry it indefinitely otherwise.

## Verification pass condition

Treat the repair as complete only when all of these hold:

- `docker compose ps` shows `consumer` and `webserver` as `Up` with a stable uptime of at least a few minutes.
- The consume directory is empty, or contains only files you deliberately set aside.
- The task list in the UI shows no job in `STARTED` or `PENDING` state older than the restart.
- A newly dropped test file appears in the document list within a minute or two, with a non-empty OCR text field.

If the queue drains but a document is missing from search, the problem is indexing rather than the consumer; [fixing an unindexed PDF](/guides/paperless-ngx-setup-paperless-ngx-pdf-not-indexed-1794659965-3/) walks through the text-layer check.

## Backup and rollback

Take a snapshot before any restart that follows a crash, because a hard kill can leave a document record half-written.

```bash
docker compose exec -T db pg_dump -U paperless paperless > /opt/paperless-ngx/backup-$(date +%F-%H%M).sql
tar -czf /opt/paperless-ngx/media-$(date +%F-%H%M).tar.gz /opt/paperless-ngx/media
```

To roll back, stop the stack, restore the SQL dump into the database container, and unpack the media archive over the existing directory. Restart with `docker compose up -d` and re-run the verification pass. Keep the pre-restart archives until you have confirmed the queue drains cleanly; deleting them early removes your only recovery point.

If the consumer restarts cleanly but documents still fail to import, the fault is likely in the volume permissions rather than the service. The guide on [fixing Docker volume permissions](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/) covers the ownership check.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## FAQ

### How do I restart just the consumer without restarting the whole stack?

Use `docker compose stop consumer` followed by `docker compose up -d consumer` from the compose directory. This leaves the database, Redis, and webserver running, so in-flight tasks and session state are preserved. Avoid `docker compose restart` on the whole project unless you have confirmed the other services are healthy.

### Will restarting the consumer lose documents that were mid-import?

No. Paperless-ngx creates the document record only after processing finishes, so a killed worker leaves the source file in the consume directory to be retried. The one exception is a file that was already moved out of consume but not yet recorded; check the consume directory and the task list after the restart to confirm nothing is orphaned.

### Why does the queue stall again right after a restart?

The offending file is still in the consume directory. Move it to a holding folder, restart the consumer, and confirm the rest of the queue drains. Then test that single file on its own to see whether it is corrupt, encrypted, or simply very large.

### Is it safe to delete the consume directory contents to clear the queue?

Only if you have already copied those files elsewhere. Deleting them discards the originals, and Paperless-ngx has no record of them to reprocess. Move them to a holding folder instead, and restore them one at a time once the consumer is stable.

If the queue keeps stalling across restarts and the logs point at several services at once, the [diagnostic kit](/diagnostic-kit/) collects the compose state, logs, and volume permissions in one pass. For environments with custom mounts or multiple consumers, you can also [book a short review](/#consult) rather than guessing at the restart order.
