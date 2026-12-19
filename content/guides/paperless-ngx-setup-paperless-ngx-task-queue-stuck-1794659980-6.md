---
title: "Paperless-ngx Task Queue Stuck: Drain Pending Tasks Without Data Loss"
description: "Trace why Paperless-ngx tasks stay pending, clear the queue without losing documents, and verify the consumer returns to idle."
seo_title: "Paperless-ngx Task Queue Stuck: Diagnose and Drain Pending Tasks"
seo_description: "Trace why Paperless-ngx tasks stay pending, clear the queue without losing documents, and verify the consumer returns to idle."
keywords:
  - "paperless ngx task queue stuck"
date: "2026-11-16T11:04:07+08:00"
publishDate: "2026-11-16T11:04:07+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

A Paperless-ngx task queue that never drains usually means the consumer process is blocked on one document, not that the queue itself is corrupt. The pending task sits at the head of the queue, every later import waits behind it, and the web UI keeps showing the same document in a working state. The most common root cause is a single file that fails during OCR or parsing and is retried in a loop, followed by a stopped or crash-looping consumer container.

This guide covers how to confirm which of those is happening, how to clear the **paperless ngx task queue stuck** condition without deleting source files, and how to verify the queue is genuinely idle afterward.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Tasks stay "PENDING" with no progress for minutes | Consumer container stopped or crash-looping | `docker compose ps` and `docker compose logs consumer` |
| One document stuck in "WORKING", later imports queued behind it | Single file failing OCR or parsing repeatedly | Task log for that document ID in the admin or `docker compose logs -f consumer` |
| Queue drains but documents never appear | Consume folder permissions or wrong volume mount | `docker compose exec webserver ls -l /usr/src/paperless/consume` |
| Tasks fail with "File path not found" | Watched volume path mismatch between host and container | Compare `PAPERLESS_CONSUME_DIR` with the compose volume mapping |
| Queue clears, then refills with the same file | Duplicate detection disabled or file re-copied into consume | Check `PAPERLESS_CONSUMER_RECURSIVE` and the consume directory contents |

## Confirm where the queue is actually blocked

Start with the container state. Paperless-ngx runs the queue worker in the `consumer` service, and the web UI will happily show pending tasks even when that service is down.

```bash
docker compose ps
docker compose logs --tail=200 consumer
```

Look for a repeating traceback. A loop on the same filename is the clearest signal that one document is poisoning the queue. If the logs end abruptly with no error, the container is likely being killed by memory limits during OCR on a large PDF.

Next, list the pending tasks from the Django shell. This gives you task IDs and document IDs without relying on the UI:

```bash
docker compose exec webserver python3 manage.py shell -c "
from celery.result import AsyncResult
from paperless.celery import app
inspector = app.control.inspect()
print(inspector.active())
print(inspector.reserved())
"
```

If `active()` shows a task that has been running far longer than a normal import, note the document ID. That is the file to isolate. If both `active()` and `reserved()` are empty but the UI still shows pending work, the consumer is not picking up tasks at all and you should treat it as a service problem rather than a document problem.

For a document-level view, open the admin at `/admin/documents/document/` and sort by the modified date, or check the task result in the UI under the document's detail page. The task log there shows the exact exception, which is usually more useful than the container log because it is tied to one file.

## Isolate the failing document before clearing anything

Do not delete the queue first. Move the suspect file out of the consume directory and let the queue drain around it.

```bash
# On the host, inside your compose project directory
mkdir -p ../consume-quarantine
docker compose exec webserver ls -l /usr/src/paperless/consume
```

Identify the file by name from the task log, then move it on the host from the directory mapped to `/usr/src/paperless/consume`. If the file is already gone from consume but the task still retries, the failure is in the document store step, and you should check disk space and the `media` volume permissions.

If the failure is a permissions error, the fix is covered in [Paperless-ngx Docker volume permission: fix denied upload and import access](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/). If the error is a missing path, see [Paperless-ngx file path not found: fix the watched import volume](/guides/paperless-ngx-setup-paperless-ngx-file-path-not-found-1794659969-4/).

## Safe repair sequence

Work in this order. Each step is reversible, and you should stop as soon as the queue drains.

1. **Quarantine the failing file.** Move it out of the consume directory on the host. Do not delete it.
2. **Restart the consumer only.** `docker compose restart consumer` clears the in-memory task state without touching the database.
3. **Watch the queue drain.** `docker compose logs -f consumer` should show the remaining files processing in order.
4. **If the queue still does not move**, restart the full stack with `docker compose down && docker compose up -d`. This clears stale Celery state in Redis.
5. **If tasks are stuck in the database**, purge only the pending ones from the shell:

```bash
docker compose exec webserver python3 manage.py shell -c "
from django_celery_results.models import TaskResult
TaskResult.objects.filter(status='PENDING').delete()
"
```

Only run that purge after you have confirmed no consumer task is actively running. Purging while a task is active can leave a document half-imported.

### Verification pass condition

The repair is complete when all of the following are true at the same time:

- `docker compose ps` shows `consumer` as `Up` with a stable uptime of at least two minutes.
- `docker compose logs --tail=50 consumer` shows no repeating traceback.
- The UI task list shows no tasks in `PENDING` or `WORKING` state.
- A test file dropped into the consume directory appears in the document list within a normal import window.

If the test file imports and the queue stays empty, the stuck condition is resolved. If the test file also stalls, the problem is environmental, not document-specific, and you should re-check volume mappings and permissions before doing anything else.

### Backup and rollback

Before purging task results or restarting the stack, take a database backup so you can restore the queue state if something goes wrong:

```bash
docker compose exec -T db pg_dump -U paperless paperless > paperless-backup-$(date +%F-%H%M).sql
```

Keep the quarantined file until you have confirmed the document imports cleanly after a fix. If you need to roll back, restore the SQL dump into a fresh database container, then restart the stack. The quarantined file can be moved back into consume once the underlying cause is corrected.

## FAQ

### Why do tasks stay pending after I restart the consumer?

Pending tasks live in the database and Redis, not in the consumer process. Restarting the consumer clears in-memory state but leaves queued task records intact. If the consumer is healthy and tasks still sit in `PENDING`, check that the Redis service is reachable from the consumer container and that `PAPERLESS_REDIS` points to the correct host.

### Can I delete pending tasks from the web UI?

The UI shows task status but does not offer a bulk purge. Use the Django shell command shown above to remove `PENDING` records, or dismiss individual tasks from the task list if your version supports it. Always confirm no task is actively running first.

### What if the queue drains but the document is missing?

The document may have failed after the task was marked complete, usually during the store or index step. Check the document store volume for free space and confirm the `media` directory is writable by the consumer user. A document that fails indexing often shows an empty text layer; see [Paperless-ngx OCR produces an empty document: diagnose the text layer](/guides/paperless-ngx-setup-paperless-ngx-ocr-empty-text-1794645797-5/) for that path.

### Does clearing the queue delete my original files?

No. Purging task results removes queue records only. Source files in the consume directory and imported documents in the media volume are untouched. The risk is leaving a document half-imported if you purge while a task is active, which is why the verification step matters.

## When the queue keeps stalling

If you have isolated the file, restarted the consumer, confirmed permissions, and the queue still stalls on new imports, the problem is likely in the environment rather than a single document. Volume mapping mismatches, resource limits during OCR, and Redis connectivity issues all produce the same symptom. For a structured check of those layers, the [diagnostic kit](/diagnostic-kit/) walks through the container, volume, and service checks in order. If you would rather have the environment reviewed directly, you can [book a consultation](/#consult) and bring the consumer logs and compose file.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

For related queue and import problems, see [Paperless-ngx consumer service restart: clear a stuck consume queue safely](/guides/paperless-ngx-setup-paperless-ngx-consumer-service-restart-1794659961-2/) and [Paperless-ngx duplicate documents on re-import: fix the deduplication check](/guides/paperless-ngx-setup-paperless-ngx-duplicate-documents-1794645793-4/).
