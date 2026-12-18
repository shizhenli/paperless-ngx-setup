---
title: "Paperless-ngx Task Queue Stuck: Diagnose a Consume Job That Never Finishes"
description: "A file stays in the consume queue and never becomes searchable. Diagnose the Paperless-ngx task queue stuck condition with Docker checks, worker logs, and a safe recovery test."
seo_title: "Paperless-ngx Task Queue Stuck: Fix a Consume Job That Never Finishes"
seo_description: "A file stays in the consume queue and never becomes searchable. Diagnose the Paperless-ngx task queue stuck condition with Docker checks, worker logs, and a safe recovery test."
keywords:
  - "paperless ngx task queue stuck"
date: 2026-12-18T11:04:51+08:00
publishDate: 2026-12-18T11:04:51+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

Your watched import volume received a file, but it sits in the consume queue and never turns into a searchable document. Let's diagnose it before you clear anything.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the queue is actually stuck

Open the Paperless-ngx admin or the tasks view and note the task ID and its timestamp. Then check the worker container:

```bash
docker compose ps
docker compose logs --tail=80 webserver
docker compose logs --tail=80 worker
```

Look for a repeated retry, a traceback, or a worker that is not processing. If the task shows queued with no new log lines for several minutes, treat it as a **paperless ngx task queue stuck** condition and continue below.

## Check the input file and volume

Inspect the file inside the consume volume:

```bash
docker compose exec webserver ls -l /usr/src/paperless/consume
```

Interpretation: a zero-byte file, a file still being copied, or permissions that differ from the paperless user will block consumption. Confirm the volume mount matches the path Paperless-ngx expects, and that the file is fully written before the watcher picks it up.

## Verification test

Place a small known-good PDF into the consume volume. Watch the worker logs and the tasks view. If the test file becomes a document, the original file is the problem; if it also stalls, the worker or queue is the problem. Restart only the worker with `docker compose restart worker` and repeat the test.

## Rollback and recovery

Before deleting or requeuing the stuck task, copy the original file out of the consume volume. If a restart does not clear the task, stop the stack, move the file to a safe folder, and restart. Re-import it only after the queue is empty. If the task still will not clear, [Ask for help](/#consult) with the task ID and worker logs.
