---
title: "Paperless-ngx Task Queue Stuck: Clear a Consume Backlog Before It Clears"
description: "A practical troubleshooting guide for when a file stays in the Paperless-ngx consume queue and never becomes a searchable document in Docker with a watched import volume."
seo_title: "Paperless-ngx Task Queue Stuck: Diagnose and Fix Consume Backlog"
seo_description: "A practical troubleshooting guide for when a file stays in the Paperless-ngx consume queue and never becomes a searchable document in Docker with a watched import volume."
keywords:
  - "paperless ngx task queue stuck"
date: 2026-12-14T09:05:17+08:00
publishDate: 2026-12-14T09:05:17+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

## Understand the symptom

You drop a file into your watched import volume, but it remains in the consume queue and never becomes a searchable document. This is a common **paperless ngx task queue stuck** scenario, and it usually means the consumer process is blocked or not running.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Check the task queue and worker

First, open the Paperless-ngx admin or dashboard and look at the task queue. If the same task stays in a pending or started state for more than a few minutes, note its ID. Then check your Docker containers:

- Run `docker ps` and confirm the `paperless-webserver` and `paperless-consumer` containers are running.
- Run `docker logs <consumer-container> --tail 100` and look for errors such as permission denied, database connection failures, or repeated retries.
- If the consumer container is stopped or restarting, the queue will not progress. Restart it with `docker restart <consumer-container>` and watch the logs again.

If the logs show a permission error on the import volume, fix the ownership of the watched folder so the consumer user can read and move files.

## Verification test

Place a small, simple PDF into the watched volume. Within a minute or two, the task should move from pending to success, and the document should appear in the documents list. If it does, the queue is flowing again.

## Rollback and recovery

If a restart does not clear the stuck task, stop the consumer, remove the stuck task from the queue via the admin interface, then start the consumer again. Keep the original file in the import volume so it can be reprocessed. If the problem returns, [Ask for help](/#consult) before deleting any data.
