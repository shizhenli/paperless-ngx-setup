---
title: "Paperless-ngx Task Queue Stuck: Diagnose a Consume File That Never Completes"
description: "A practical fix for when a Paperless-ngx Docker watched import leaves a file stuck in the consume queue. Check worker status, volume permissions, and task logs, then verify recovery."
seo_title: "Paperless-ngx Task Queue Stuck: Fix a Consume File That Never Completes"
seo_description: "A practical fix for when a Paperless-ngx Docker watched import leaves a file stuck in the consume queue. Check worker status, volume permissions, and task logs, then verify recovery."
keywords:
  - "paperless ngx task queue stuck"
date: 2026-12-10T09:03:08+08:00
publishDate: 2026-12-10T09:03:08+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You dropped a file into the watched import volume, and it now sits in the consume queue without becoming a searchable document.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the queue is actually stuck
Open the task queue in the Paperless-ngx UI and note the task ID and timestamp. Wait two to three minutes. If the timestamp and status do not change, the task is stuck rather than merely slow. Check that the file is still present in the import volume; a file that vanished mid-import will leave a stalled task.

## Check the worker and permissions
Run `docker compose ps` and confirm the worker container is running and not restarting. Then inspect its logs with `docker compose logs worker --tail=100`. Look for permission errors, missing OCR tools, or repeated retries. A result showing the worker exited or cannot read the file means the import volume is mounted with the wrong permissions or path. Verify the host directory maps to the container's consume path and that the worker user can read it.

## Clear and retry the task
If the worker is healthy but the task remains queued, restart only the worker container. Watch the queue for one minute. If the task still does not move, remove the stuck task from the queue, move the file out of the import volume, and place it back in. This is your rollback: the original file is unchanged, so no data is lost.

## Verification test
After the retry, confirm the task reaches success and the document appears in search with extracted text. If it still fails, the file may be corrupt or unsupported. For a guided diagnosis of this **paperless ngx task queue stuck** condition, [ask for help](/#consult).
