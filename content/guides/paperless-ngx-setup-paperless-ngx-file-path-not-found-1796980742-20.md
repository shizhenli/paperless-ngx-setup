---
title: "Watched Import Folder Ignored: Diagnose the File Path Before You Rebuild"
description: "Files dropped into your Docker watched import folder are ignored by Paperless-ngx. Run these path checks before rebuilding the container."
seo_title: "Paperless-ngx File Path Not Found: Watched Import Folder Ignored"
seo_description: "Files dropped into your Docker watched import folder are ignored by Paperless-ngx. Run these path checks before rebuilding the container."
keywords:
  - "paperless ngx file path not found"
date: 2026-12-17T11:04:51+08:00
publishDate: 2026-12-17T11:04:51+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You placed files in the watched import folder, but Paperless-ngx never consumes them, and you are stuck at the watched import folder is not detected step before any controlled diagnosis.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the container sees the path

Open a shell inside the Paperless container and list the watched folder exactly as configured, for example `ls -la /usr/src/paperless/consume`. If the directory is missing or empty while your host folder has files, the mount is wrong. Check `docker inspect` on the container and compare the host path on the left of the volume mapping with the container path on the right. A typo or relative host path produces a **paperless ngx file path not found** condition, and the watcher silently ignores the folder.

## Check permissions and ownership

The consume process runs as a specific UID. Run `id` inside the container, then `stat` the mounted folder on the host. If the folder owner or group does not match, files may be listed but unreadable. Set ownership to the container user and keep permissions readable. Also confirm the files are regular files, not symlinks pointing outside the mount.

## Verification test

Create a small text file directly inside the container path with `touch /usr/src/paperless/consume/test.txt`, then watch the logs for a consume event. If the container-side file triggers processing but host-side files do not, the problem is the host mount, not Paperless. Remove the test file afterward.

## Rollback and recovery

Before changing volume mappings, note the current `docker run` or compose configuration. If a rebuild leaves the folder still undetected, restore the previous mapping and permissions, then retry one change at a time so you can identify which adjustment broke detection. If the path checks stay inconclusive, [Ask for help](/#consult) with your compose file and `docker inspect` output.
