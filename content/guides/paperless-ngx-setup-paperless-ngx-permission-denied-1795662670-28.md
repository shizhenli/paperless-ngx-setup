---
title: "Paperless-ngx Permission Denied: Fix Docker Import Volume Access"
description: "Troubleshoot Paperless-ngx permission denied errors when the Docker container cannot read the import volume or write the document store. Step-by-step checks and verification."
seo_title: "Paperless-ngx Permission Denied: Fix Docker Import Volume Access — Diagnostic Path"
seo_description: "Troubleshoot Paperless-ngx permission denied errors when the Docker container cannot read the import volume or write the document store. Step-by-step checks and verification."
keywords:
  - "paperless ngx permission denied"
date: 2026-12-06T09:05:09+08:00
publishDate: 2026-12-06T09:05:09+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You are running Paperless-ngx in Docker with a watched import volume, and uploads or volume access are denied before you can diagnose the cause.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the container user and volume ownership
The container usually runs as a non-root user (often UID 1000). Check the container's user with `docker exec <container> id`. Then inspect the host directory permissions with `ls -ld /path/to/import` and `ls -ld /path/to/media`. If the owner UID does not match the container user, the container cannot read the import volume or write the document store. The fix is to align ownership: `sudo chown -R 1000:1000 /path/to/import /path/to/media` (replace 1000 with the container's actual UID/GID).

## Check Docker volume mounts and SELinux labels
Run `docker inspect <container>` and look at the Mounts section. Confirm the host path is mounted to the expected container path, such as `/usr/src/paperless/consume`. If the host uses SELinux, add the `:z` or `:Z` suffix to the volume mount in docker-compose.yml, for example `- ./consume:/usr/src/paperless/consume:z`. Without this, the container may be blocked even when Unix permissions look correct. This is a common cause of **paperless ngx permission denied** on import volumes.

## Verification test
Place a small test file into the host import directory. Then run `docker exec <container> ls -l /usr/src/paperless/consume` and `docker exec <container> touch /usr/src/paperless/media/testfile`. If both commands succeed, permissions are restored. If `touch` fails, recheck the media directory ownership.

## Rollback and recovery
If changing ownership breaks other host services, revert with `sudo chown -R <original-owner>:<original-group> /path/to/import`. For a safer approach, add the container user to a shared group instead of changing ownership globally.

If the checks still fail, [ask for help](/#consult) with your docker-compose.yml and permission output.
