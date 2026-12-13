---
title: "Paperless-ngx Upload Permission Denied: Diagnose and Fix Docker Volume Access"
description: "Troubleshoot paperless ngx upload permission denied in Docker. Check UID/GID, volume ownership, and run a verification test to restore import and document store access."
seo_title: "Paperless-ngx Upload Permission Denied in Docker: Fix Volume Access"
seo_description: "Troubleshoot paperless ngx upload permission denied in Docker. Check UID/GID, volume ownership, and run a verification test to restore import and document store access."
keywords:
  - "paperless ngx upload permission denied"
date: 2026-12-13T09:05:13+08:00
publishDate: 2026-12-13T09:05:13+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You're running Paperless-ngx in Docker with a watched import volume, and uploads fail with permission denied before you can diagnose the cause.

## Confirm the Failure Point

First, identify whether the container cannot read the import volume or write the document store. Run:

```
docker exec -it paperless-ngx ls -la /usr/src/paperless/consume
docker exec -it paperless-ngx touch /usr/src/paperless/media/testfile
```

If the first command returns permission denied or an empty listing, the import volume is unreadable. If the second fails, the document store is unwritable. Note the UID/GID shown by `id` inside the container; Paperless-ngx typically runs as user 1000.

## Check Host Ownership

On the host, inspect the mounted directories:

```
ls -ln /path/to/consume /path/to/media
```

The numeric owner must match the container user. If the host directory is owned by root or another UID, the container cannot access it. Correct ownership with `chown -R 1000:1000 /path/to/consume /path/to/media`, adjusting the IDs to match your container user.

## Verify the Fix

Place a test file in the import volume and watch the logs:

```
docker exec -it paperless-ngx touch /usr/src/paperless/consume/test.pdf
docker logs -f paperless-ngx
```

A successful consume confirms access is restored. If the file remains unprocessed, recheck the volume mount path in your compose file.

## Rollback Note

If changing ownership breaks other services, record the original owner with `stat` before modifying, then restore it with `chown` using the saved values. Avoid recursive changes on shared volumes without a backup.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

If the **paperless ngx upload permission denied** error persists after these checks, the container user or volume mapping may need adjustment. [Ask for help](/#consult) to review your Docker configuration safely.
