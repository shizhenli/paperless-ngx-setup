---
title: "Paperless-ngx Document Stuck in Consume: Read the Log Before You Restart"
description: "Trace why a Paperless-ngx document sits in consume: read worker logs, check file ownership and OCR, then repair and verify safely."
seo_title: "Paperless-ngx Document Stuck in Consume: Diagnose the Worker"
seo_description: "Trace why a Paperless-ngx document sits in consume: read worker logs, check file ownership and OCR, then repair and verify safely."
keywords:
  - "paperless ngx document stuck in consume"
date: "2026-11-15T18:51:33+08:00"
publishDate: "2026-11-15T18:51:33+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

A document that never leaves the consume directory usually means the consumer worker is failing on that specific file, not that the whole queue is dead. The most common root cause is a file the worker cannot read or process — wrong ownership on the bind mount, a corrupt or password-protected PDF, or an OCR step that exits non-zero — so the task retries, logs an error, and the file stays put.

If you are seeing **paperless ngx document stuck in consume**, resist the urge to restart the container first. A restart clears nothing and destroys the log evidence you need. Read the worker output, identify the failing stage, then repair.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| File sits in consume, no error in UI | Worker never picked it up; watcher or inotify issue | `docker compose logs -f webserver` and confirm the consume volume is mounted |
| Task shows "FAILURE" and retries | OCR or parser error on that file | Worker log lines around the traceback |
| `Permission denied` in logs | UID/GID mismatch on the bind mount | `ls -ln` on the consume and media directories |
| File disappears but no document appears | Post-consume step failed (dedupe, storage path) | Task result detail and `media/documents/originals` |
| Queue drains but one file remains | Poison file blocking the batch | Move the file out and re-add it alone |

## Read the worker log before touching anything

The consumer runs as a Celery worker inside the `webserver` container in the standard Docker Compose deployment. Its output goes to the container log, and task results are also visible in the UI under **Tasks** (the clock icon in the top bar).

Start with the live log and filter for the failing document name:

```bash
# Follow the worker log and watch for the stuck filename
docker compose logs -f webserver | grep -i -E "consume|ocr|error|traceback"

# Or inspect the last 200 lines after the fact
docker compose logs --tail=200 webserver
```

In the Tasks view, open the failed task and read the `result` field. A traceback ending in `PermissionError`, `PDFSyntaxError`, or a Tesseract exit code tells you which stage broke. Note the exact filename — it is almost always one file, not the whole queue.

If the log shows nothing at all for the file, the worker never saw it. Confirm the consume directory is actually mounted into the container:

```bash
docker compose exec webserver ls -la /usr/src/paperless/consume
docker compose exec webserver ls -la /usr/src/paperless/media/documents/originals
```

An empty or missing listing means the volume mapping in `docker-compose.yml` is wrong or the host path does not exist. That is a mount problem, not a worker problem.

## Check ownership and permissions on the bind mount

Permission errors are the single most frequent cause of a stuck consume file. The worker runs as the `paperless` user (UID 1000 by default) and must be able to read the incoming file and write to the media and consume directories.

```bash
# Compare numeric ownership on host
ls -ln /path/to/consume /path/to/media

# Check what the container user sees
docker compose exec webserver id
docker compose exec webserver touch /usr/src/paperless/consume/.write-test
```

If the touch fails, fix ownership on the host to match the container UID/GID, then remove the test file. Do not `chmod 777` the directory; set the owner correctly instead. For a deeper walkthrough of UID mapping and volume mounts, see [Paperless-ngx Docker Volume Permission: Fix Denied Upload and Import Access](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/).

## Isolate the poison file

When the log points to one file, move it out of the consume directory and process it separately. This confirms whether the file itself is the problem or whether the queue is backed up.

```bash
# Move the suspect file aside
mv /path/to/consume/problem.pdf /tmp/problem.pdf

# Watch the queue drain
docker compose logs -f webserver
```

If the remaining files process normally, the problem is that document. Common culprits: encrypted PDFs, scanned images with no text layer, and files with unusual characters in the name. For empty-text scans, see [Paperless-ngx OCR Produces an Empty Document: Diagnose the Text Layer](/guides/paperless-ngx-setup-paperless-ngx-ocr-empty-text-1794645797-5/).

## Safe repair steps

1. **Stop the worker** so it does not retry mid-repair: `docker compose stop webserver`.
2. **Fix ownership** on the consume and media directories to match the container UID/GID.
3. **Move the poison file** to a staging folder outside the consume path.
4. **Restart the stack**: `docker compose up -d`.
5. **Re-add the file alone** and watch the log for a clean pass.

If the queue itself is wedged rather than one file, follow [Paperless-ngx Task Queue Stuck: Clear the Consume Queue Safely](/guides/paperless-ngx-setup-paperless-ngx-task-queue-stuck-1794659980-6/) before restarting.

## Verification pass condition

You are done when all of the following are true:

- The consume directory is empty (or contains only files you intentionally staged).
- The Tasks view shows the document as **SUCCESS**, not **FAILURE** or **PENDING**.
- The document appears in the Documents list and its text is searchable.
- `docker compose logs webserver` shows no new traceback after the file was processed.

If the file processes but produces an empty document, the OCR stage is the remaining issue — check the text layer before declaring success.

## Backup and rollback

Before any repair, snapshot the two directories that matter:

```bash
tar -czf paperless-backup-$(date +%F).tar.gz \
  /path/to/consume /path/to/media/documents/originals
```

If a repair makes things worse, stop the stack, restore the archive over the same paths, fix ownership again, and restart. Keep the original poison file in `/tmp` until you have confirmed the document is indexed correctly.

## FAQ

### Why does my document stay in consume with no error message?

The worker likely never picked it up. Check that the consume volume is mounted into the container and that the file is readable by the `paperless` user. A silent watcher failure or a missing mount produces exactly this symptom.

### Can I just delete the stuck file from consume?

You can, but you lose the evidence. Move it to a staging folder first, confirm the queue drains, then decide whether to re-add it. Deleting outright hides whether the cause was the file or the worker.

### Why does the task show FAILURE but the file is gone from consume?

The worker moved the file into processing and failed after that point — often during deduplication or storage path assignment. Read the task `result` field for the traceback and check `media/documents/originals` for a partial copy.

### Do I need to restart the whole stack after fixing permissions?

Restarting the `webserver` service is usually enough. A full `docker compose up -d` is safer if you changed volume mappings in `docker-compose.yml`, because those require container recreation.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

For environments with multiple workers, external storage, or custom OCR pipelines, the [diagnostic kit](/diagnostic-kit/) walks through the full dependency chain. If you would rather have the queue traced end to end, you can [book a consultation](/#consult).
