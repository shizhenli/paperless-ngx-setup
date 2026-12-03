---
title: "Paperless-ngx Task Queue Stuck: Why a File Never Leaves the Consume Queue"
description: "A file sits in the Paperless-ngx consume queue and never becomes searchable. Check worker state, volume permissions, and queue depth, then verify with a test file."
seo_title: "Paperless-ngx Task Queue Stuck: Why a File Never Leaves the Consume Queue"
seo_description: "A file sits in the Paperless-ngx consume queue and never becomes searchable. Check worker state, volume permissions, and queue depth, then verify with a test file."
keywords:
  - "paperless ngx task queue stuck"
date: 2026-12-01T09:04:57+08:00
publishDate: 2026-12-01T09:04:57+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

Your file has been sitting in the consume queue for a while and never turns into a searchable document, so you want to find out why before changing anything.

## Confirm the queue is actually stuck

Open the task queue in the web UI and note the task ID and its status. If it shows pending or started with no progress after several minutes, the consumer is not picking it up. Run `docker compose ps` and confirm both the webserver and the consumer (worker) containers are up. Then run `docker compose logs --tail=100 consumer` and look for a repeated error or a silent stop. A log that ends abruptly with no new lines usually means the worker crashed or is waiting on a lock.

## Check the import volume and permissions

Run `docker compose exec consumer ls -la /usr/src/paperless/consume` and compare the owner and mode with the UID and GID set in your compose file. If the consumer cannot read the file, it stays queued. Also check `docker compose exec consumer df -h` for a full disk; a full volume blocks processing without a clear error. If the queue shows many pending tasks, the worker may simply be backed up, so let it drain before assuming a fault. This is the most common cause of a **paperless ngx task queue stuck** situation.

## Verification test

Drop a small, text-based PDF into the watched folder. Watch the queue for two minutes. If it moves to success and the document becomes searchable, the original file was the problem; if it also stalls, the worker or volume is still broken.

## Rollback and recovery

If you changed permissions or compose settings, revert them and restart the stack with `docker compose down && docker compose up -d`. The original file remains in the consume folder, so no data is lost. If the queue still will not move, [ask for help](/#consult) with your task ID and recent consumer logs.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")
