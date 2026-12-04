---
title: "Paperless-ngx Watch Folder Not Importing: A Controlled Diagnosis"
description: "Troubleshoot a Paperless-ngx Docker watch folder that ignores files. Check volume mapping, permissions, and consumer logs, then verify with a test file and recover safely."
seo_title: "Paperless-ngx Watch Folder Not Importing: Fix the Watched Import Volume"
seo_description: "Troubleshoot a Paperless-ngx Docker watch folder that ignores files. Check volume mapping, permissions, and consumer logs, then verify with a test file and recover safely."
keywords:
  - "paperless ngx watch folder not importing"
date: 2026-12-04T09:05:08+08:00
publishDate: 2026-12-04T09:05:08+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You placed a PDF in the watched import folder, but Paperless-ngx never picked it up, and you are stuck before completing a controlled diagnosis. This article walks you through isolating the cause of **paperless ngx watch folder not importing** without changing unrelated settings.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the container sees the watched folder

Run `docker exec -it <container> ls -la /usr/src/paperless/consume`. If the directory is missing or empty while your host folder contains files, the volume mapping is wrong. Check `docker-compose.yml` for the consume volume line; it should map your host path to `/usr/src/paperless/consume`. If the path inside the container differs, Paperless is watching a different directory, so files are ignored.

## Check permissions and ownership

The consumer runs as the paperless user. Run `docker exec -it <container> id` and compare the UID/GID with `ls -ln` on the host folder. If the host folder is owned by root and not readable by that UID, files are silently skipped. Adjust ownership or permissions on the host, then restart the container with `docker compose restart webserver consumer`.

## Read the consumer log

Run `docker logs <consumer-container> --tail 100`. Look for lines mentioning consume or file watching. A permission error or a missing directory confirms the earlier checks. No output at all suggests the consumer is not running; verify the service is up with `docker compose ps`.

## Verification test

Create a small text file inside the host watched folder, wait up to a minute, then run `docker exec -it <container> ls -la /usr/src/paperless/consume`. If the file appears inside the container, the mapping works. Then check the Paperless dashboard for a new document. If it appears, the watch folder is restored.

## Rollback and recovery

If changes break startup, revert the compose volume line and restart. Keep a copy of the original file before editing. If the issue persists after these checks, [ask for help](/#consult).
