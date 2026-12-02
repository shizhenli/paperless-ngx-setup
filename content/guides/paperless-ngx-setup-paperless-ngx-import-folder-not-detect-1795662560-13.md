---
title: "Why Paperless-ngx Ignores Files in Your Docker Watched Folder"
description: "Troubleshoot why Paperless-ngx in Docker ignores files in the watched import folder, with concrete checks, a verification test, and a safe rollback."
seo_title: "Paperless-ngx Import Folder Not Detected: Docker Watch Fix"
seo_description: "Troubleshoot why Paperless-ngx in Docker ignores files in the watched import folder, with concrete checks, a verification test, and a safe rollback."
keywords:
  - "paperless ngx import folder not detected"
date: 2026-12-02T09:04:58+08:00
publishDate: 2026-12-02T09:04:58+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You placed files in the watched folder, but Paperless-ngx in Docker never picks them up, and you are stuck before a controlled diagnosis is complete.

## Confirm the container sees the same folder

First, verify the host path is actually mounted into the container. Run `docker inspect <container> --format '{{json .Mounts}}'` and look for the import volume. The source must be the exact host directory you are writing to, and the destination must match the watched folder path in your configuration. If the source is a parent directory, files may be landing outside the mount. If the destination differs from the configured watch path, Paperless is watching an empty location. A missing or mismatched entry here explains why the **paperless ngx import folder not detected** symptom appears even though files exist on the host.

## Check permissions and file visibility

Enter the container with `docker exec -it <container> sh` and list the watched folder. If your files are absent, the mount is wrong. If they are present but unreadable, the container user lacks read access. Confirm the container user with `id` and compare ownership on the host. Files owned by root with restrictive modes are commonly ignored. Also confirm the folder is not nested inside a path Paperless excludes.

## Verify the consumer is running

Check `docker logs <container>` for consumer startup lines and permission errors. Then run a verification test: create a small text file directly inside the container's watched folder using `docker exec`, wait for the polling interval, and watch the logs for a consume event. If the file is processed, the host-side mount or permissions are at fault. If nothing happens, the watch path or consumer configuration is wrong.

## Rollback and recovery

Before changing mounts, stop the container and back up your compose file and data directory. If a mount edit breaks startup, restore the previous compose file and restart. For persistent issues,

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult).
