---
title: "Paperless-ngx File Path Not Found: Restore Watched Folder Detection in Docker"
description: "Troubleshoot Paperless-ngx when files in a watched import folder are ignored. Learn exact checks to restore detection and fix the paperless ngx file path not found error."
seo_title: "Paperless-ngx File Path Not Found: Fix Watched Import Folder"
seo_description: "Troubleshoot Paperless-ngx when files in a watched import folder are ignored. Learn exact checks to restore detection and fix the paperless ngx file path not found error."
keywords:
  - "paperless ngx file path not found"
date: 2026-12-05T09:05:00+08:00
publishDate: 2026-12-05T09:05:00+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You placed files in the watched import folder, but Paperless-ngx ignores them, and you're stuck at the watched import folder is not detected step. Here's how to diagnose and fix this without guesswork.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Check the container's view of the volume

First, confirm the path inside the container. Run `docker exec -it <container_name> ls -la /usr/src/paperless/consume`. If you see your files, the volume is mounted correctly. If the directory is empty or missing, the mount is wrong. Compare the host path in your `docker-compose.yml` with the container path—they must match exactly. A common mistake is a typo in the volume line, leading to a **paperless ngx file path not found** error.

## Verify permissions and ownership

Paperless-ngx runs as a specific user (often UID 1000). Check ownership with `docker exec -it <container_name> ls -ln /usr/src/paperless/consume`. The files should be owned by the same UID. If not, adjust permissions on the host: `sudo chown -R 1000:1000 /path/to/consume`. Also ensure the folder is readable and writable by that user.

## Confirm the consume directory setting

In `docker-compose.yml`, the environment variable `PAPERLESS_CONSUME_DIR` should point to the container path (e.g., `/usr/src/paperless/consume`). If it's missing or incorrect, Paperless won't watch the folder. After any change, restart the container: `docker-compose restart webserver`.

## Verification test

Create a test file: `echo test > /path/to/consume/test.txt`. Wait a few seconds, then check the Paperless logs: `docker-compose logs -f webserver`. You should see a message about consuming the file. If not, re-examine the mount and permissions.

## Rollback and recovery

If changes break the setup, revert to your previous `docker-compose.yml` and restart. Always back up the file before editing. For persistent issues, [ask for help](/#consult) to get personalized guidance.
