---
title: "Paperless-ngx Watched Import Folder Not Detected: Resolve File Path Errors"
description: "Troubleshoot Paperless-ngx when files in the Docker watched import folder are ignored. Step-by-step checks for volume mounts, permissions, and path errors to restore detection."
seo_title: "Paperless-ngx File Path Not Found: Fix Watched Import Folder Detection"
seo_description: "Troubleshoot Paperless-ngx when files in the Docker watched import folder are ignored. Step-by-step checks for volume mounts, permissions, and path errors to restore detection."
keywords:
  - "paperless ngx file path not found"
date: 2026-12-13T11:04:50+08:00
publishDate: 2026-12-13T11:04:50+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You placed files in the watched import folder, but Paperless-ngx ignores them and the folder is not detected.

## Check the Container's View of the Volume

First, confirm the container sees the same path you're using on the host. Run `docker exec -it paperless-ngx ls -la /usr/src/paperless/consume` (adjust if your consume path differs). If you get "No such file or directory" or an empty listing, the volume mount is wrong. Compare your `docker-compose.yml` volume line: it should map a host directory to the container's consume path, like `- ./consume:/usr/src/paperless/consume`. A typo in either side causes a **paperless ngx file path not found** error in the logs. Fix the mapping and restart the container.

## Verify Permissions and Ownership

If the path exists but files are invisible, check ownership. The container runs as user `paperless` (UID 1000 by default). On the host, run `ls -ln ./consume` and ensure files are readable by that UID. If not, adjust with `chown -R 1000:1000 ./consume` or set `PAPERLESS_UID`/`PAPERLESS_GID` in your environment to match your host user. Also confirm the folder is not mounted read-only; the consumer needs write access to move processed files.

## Run a Verification Test

Create a small text file directly on the host inside the watched folder: `echo "test" > ./consume/test.txt`. Wait up to a minute (the consumer polls periodically). Then check the Paperless-ngx dashboard for a new document. If it appears, detection works. If not, inspect container logs with `docker logs paperless-ngx` for path or permission errors.

## Rollback and Recovery

If changes break the setup, revert your `docker-compose.yml` to the last working version and restart. Your original documents remain safe in the media directory; only the consume folder mapping is affected.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

Still stuck? [Ask for help](/#consult) for a guided diagnosis.
