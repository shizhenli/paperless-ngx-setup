---
title: "Paperless-ngx Document Stuck in Consume: When a File Never Leaves the Queue"
description: "Troubleshoot a Paperless-ngx Docker file that stays in the consume queue and never becomes a searchable document, with specific checks and a verification test."
seo_title: "Paperless-ngx Document Stuck in Consume: Fix a File That Never Becomes Searchable"
seo_description: "Troubleshoot a Paperless-ngx Docker file that stays in the consume queue and never becomes a searchable document, with specific checks and a verification test."
keywords:
  - "paperless ngx document stuck in consume"
date: 2026-11-29T11:04:12+08:00
publishDate: 2026-11-29T11:04:12+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

## Troubleshooting

You have a watched import volume in Docker, and a file has been sitting in the consume queue without turning into a searchable document. Start by confirming what the consumer is actually doing. Run `docker compose logs -f webserver` (or your consumer service name) and look for the last line mentioning the file. If the log stops at "Consuming" with no OCR or parse message, the worker is blocked before processing. If it repeats a permission or path error, note the exact path. Next, check the queue itself: `docker compose exec webserver python manage.py document_consumer --help` is not a status command, so instead inspect the task list with `docker compose exec webserver python manage.py shell` and query `Document.objects.filter(title__icontains='yourfilename')` to see whether a document record exists but is not indexed. A record with no content suggests the consumer stalled mid-task; no record means the file was never picked up. Verify the watched volume is mounted read-write and that the container user can read the file: `docker compose exec webserver ls -l /usr/src/paperless/consume`. A file owned by root with mode 600 will stall the consumer. For a verification test, copy a small text file into the consume volume and watch the logs; it should move to the processed folder within a minute. If it does, the original file is likely corrupt or password-protected, so remove it from the queue and re-add a clean copy. If nothing moves, restart the consumer service and recheck. As a rollback, move the stuck file out of the consume volume before restarting, so a failed retry does not loop. If the queue remains blocked after these checks,

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult) with the log excerpt and file permissions. This resolves the common case of a **paperless ngx document stuck in consume** due to a blocked worker or unreadable file.
