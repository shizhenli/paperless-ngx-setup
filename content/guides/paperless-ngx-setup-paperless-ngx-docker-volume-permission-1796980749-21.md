---
title: "Paperless-ngx Docker Volume Permission: Restore Access to the Import Volume and Document Store"
description: "Resolve Paperless-ngx Docker volume permission errors when the container cannot read the import volume or write the document store. Step-by-step checks, verification, and rollback."
seo_title: "Paperless-ngx Docker Volume Permission: Fix Access Denied on Import Volume"
seo_description: "Resolve Paperless-ngx Docker volume permission errors when the container cannot read the import volume or write the document store. Step-by-step checks, verification, and rollback."
keywords:
  - "paperless ngx docker volume permission"
date: 2026-12-18T09:05:13+08:00
publishDate: 2026-12-18T09:05:13+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You are running Paperless-ngx in Docker with a watched import volume, and the container cannot read the import volume or write the document store, leaving you stuck at an access-denied step before a controlled diagnosis.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Check ownership and permissions on the host

On the Docker host, run `ls -ld /path/to/import` and `ls -ld /path/to/media`. The container's user (often UID 1000) must have read and execute on the import directory and read/write on the document store. If the owner is root or another UID, note that mismatch. Also run `docker exec -it paperless-ngx id` to confirm the container user's UID and GID. If the host directory is owned by a different UID, the container cannot access it. This is the most common **paperless ngx docker volume permission** failure.

## Interpret the results

If the host directory shows `drwx------` for root and the container runs as UID 1000, access is denied. If the document store is writable by root only, uploads will fail. Correct by changing ownership on the host: `sudo chown -R 1000:1000 /path/to/import /path/to/media`. Then confirm with `ls -ld` that the container UID now owns both paths.

## Verification test

Restart the container: `docker compose restart paperless-ngx`. Place a small PDF into the import volume and wait for the consumer to process it. Then run `docker exec -it paperless-ngx ls -l /usr/src/paperless/consume` and check the logs for permission errors. A successful import with no access-denied lines confirms the fix.

## Rollback and recovery

If ownership changes cause other services to lose access, revert with `sudo chown -R root:root /path/to/import /path/to/media` and instead adjust the container's user mapping in `docker-compose.yml` to match the host owner. Keep a note of the original ownership before changing it. If the problem persists after these checks, [Ask for help](/#consult) with the output of `id` and `ls -ld` for both paths.
