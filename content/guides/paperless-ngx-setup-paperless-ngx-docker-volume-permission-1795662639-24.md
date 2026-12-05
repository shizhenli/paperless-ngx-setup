---
title: "Paperless-ngx Docker Volume Permission: Fix Import and Document Store Access"
description: "Resolve Paperless-ngx Docker volume permission errors when the container cannot read the import volume or write the document store. Step-by-step diagnosis and verification."
seo_title: "Paperless-ngx Docker Volume Permission Denied: Fix Import Volume Access"
seo_description: "Resolve Paperless-ngx Docker volume permission errors when the container cannot read the import volume or write the document store. Step-by-step diagnosis and verification."
keywords:
  - "paperless ngx docker volume permission"
date: 2026-12-05T11:04:46+08:00
publishDate: 2026-12-05T11:04:46+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You are running Paperless-ngx in Docker with a watched import volume, and the container reports permission denied when reading the import folder or writing to the document store.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Check ownership and permissions on the host

First, identify the user ID Paperless-ngx runs as inside the container. Run `docker exec -it <container_name> id` and note the UID and GID. Then inspect the host directories mounted as the import volume and document store: `ls -ln /path/to/import /path/to/media`. The numeric owner and group must match the container's UID/GID. If they differ, the container cannot access the files. Also check that the directories have at least read and execute permissions for the owner (and write for the document store).

## Interpret the results

If the host directory is owned by root (UID 0) but the container runs as UID 1000, access will fail. The fix is to change ownership on the host: `sudo chown -R 1000:1000 /path/to/import /path/to/media`. If you use a Docker volume instead of a bind mount, inspect it with `docker volume inspect <volume_name>` and adjust ownership inside a temporary container. This is the core **paperless ngx docker volume permission** issue: mismatched UID/GID between host and container.

## Verification test

After correcting ownership, restart the container and place a test file in the import volume. Check the container logs for consumption without permission errors. Then upload a small document through the web interface and confirm it appears in the document store. If both succeed, the permission problem is resolved.

## Rollback and recovery

If changing ownership causes other services to lose access, revert with `sudo chown -R <original_owner>:<original_group> /path/to/import /path/to/media`. Keep a note of the original ownership before making changes. For persistent issues, [ask for help](/#consult) to review your Docker compose configuration and volume mappings.
