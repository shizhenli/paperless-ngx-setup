---
title: "Paperless-ngx Upload Permission Denied: Fix the Import Volume and Document Store"
description: "Troubleshoot paperless ngx upload permission denied in Docker: check volume permissions, container user, and document store access with exact commands and a verification test."
seo_title: "Paperless-ngx Upload Permission Denied: Docker Volume Fix"
seo_description: "Troubleshoot paperless ngx upload permission denied in Docker: check volume permissions, container user, and document store access with exact commands and a verification test."
keywords:
  - "paperless ngx upload permission denied"
date: 2026-12-07T11:04:48+08:00
publishDate: 2026-12-07T11:04:48+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You are running Paperless-ngx in Docker with a watched import volume, and the container reports that it cannot read the import volume or write the document store, so uploads fail.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Check the container user and volume ownership

Run `docker exec -it <container> id` and note the UID/GID. Then on the host run `ls -ln /path/to/import` and `ls -ln /path/to/media`. The numeric owner of both directories must match the container UID/GID, or the container user must be in a group with read/write access. If the import volume is owned by root and the container runs as UID 1000, that mismatch is your cause.

## Check mount and write access from inside the container

Run `docker exec -it <container> ls -l /usr/src/paperless/consume` and `docker exec -it <container> touch /usr/src/paperless/consume/testfile`. A permission denied on touch confirms the write failure. Also run `docker exec -it <container> ls -l /usr/src/paperless/media` and try `touch /usr/src/paperless/media/testfile`. If either fails, fix ownership with `chown -R 1000:1000` on the host paths, or set the container user to match the host owner.

## Verification test

Place a small PDF in the import volume. Watch `docker logs -f <container>` for a consume task. Success means the file is moved into the document store and appears in the UI. Then remove the test files you created.

## Rollback and recovery

If a permission change breaks other services, restore the previous ownership with `chown -R <old-owner>:<old-group> /path`. Keep a note of the original UID/GID before changing anything. If the **paperless ngx upload permission denied** error persists after ownership and mount checks, collect `docker inspect` mount output and container logs before making further changes. For guided diagnosis, [ask for help](/#consult).
