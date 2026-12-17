---
title: "Paperless-ngx Upload Permission Denied: Fix Container Access to the Import Volume"
description: "Troubleshoot Paperless-ngx upload permission denied in Docker by checking volume ownership, container user mapping, and write access to the document store."
seo_title: "Paperless-ngx Upload Permission Denied: Docker Volume Access Fix"
seo_description: "Troubleshoot Paperless-ngx upload permission denied in Docker by checking volume ownership, container user mapping, and write access to the document store."
keywords:
  - "paperless ngx upload permission denied"
date: 2026-12-17T09:05:13+08:00
publishDate: 2026-12-17T09:05:13+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You are running Paperless-ngx in Docker with a watched import volume, and the container reports that it cannot read the import volume or write the document store.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Check the volume ownership and container user

Open a shell in the running container and run `id`. Note the UID and GID. Then inspect the mounted paths with `ls -ld /usr/src/paperless/consume /usr/src/paperless/data /usr/src/paperless/media`. The owner and group must match the container user, and the consume directory needs read access while data and media need write access. If the owner is root or another UID, the container cannot complete the upload or volume access step. This is the usual cause of **paperless ngx upload permission denied**.

## Correct the permissions

On the host, change ownership of the bind-mounted directories to the container UID and GID, for example `chown -R 1000:1000 /path/to/consume /path/to/data /path/to/media`, then set directory permissions to 755 and file permissions to 644. If you use a named volume, run a temporary container with the same image and apply the same ownership inside the volume. Restart the container after the change.

## Verification test

Place a small PDF in the consume directory and watch the logs for a consume event. A successful import shows the document moving into the store without permission errors. You can also run `touch /usr/src/paperless/media/testfile` inside the container; a permission error confirms the write path is still blocked.

## Rollback and recovery

If the change breaks access for another service, restore the previous ownership with `chown -R root:root` on the affected path and restart. Keep a note of the original UID and GID before editing. If the error persists after ownership and mode checks, [Ask for help](/#consult) with the output of `id` and `ls -ld` for each mount.
