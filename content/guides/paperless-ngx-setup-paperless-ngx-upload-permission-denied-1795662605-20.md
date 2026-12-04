---
title: "Paperless-ngx Upload Permission Denied: Diagnose Volume Access Before Upload"
description: "Troubleshoot paperless ngx upload permission denied when Docker cannot read the import volume or write the document store. Check UID/GID, mount paths, and verify with a test file."
seo_title: "Paperless-ngx Upload Permission Denied: Diagnose Volume Access Before Upload"
seo_description: "Troubleshoot paperless ngx upload permission denied when Docker cannot read the import volume or write the document store. Check UID/GID, mount paths, and verify with a test file."
keywords:
  - "paperless ngx upload permission denied"
date: 2026-12-04T11:04:56+08:00
publishDate: 2026-12-04T11:04:56+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You're running Paperless-ngx in Docker with a watched import volume, and uploads fail with access denied before you can complete a controlled diagnosis.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the container user and volume ownership
First, find the UID and GID Paperless-ngx runs as inside the container. Run `docker exec -it <container> id`. The output shows something like `uid=1000(paperless) gid=1000(paperless)`. Next, check the host directory that backs your import volume with `ls -ln /path/to/import`. Compare the numeric owner and group to the container's UID/GID. If they differ, the container cannot read the volume, and that is your **paperless ngx upload permission denied** cause. Fix ownership with `sudo chown -R 1000:1000 /path/to/import` and `sudo chmod -R 755 /path/to/import`, replacing 1000 with your container's actual IDs.

## Check mount paths and document store write access
Verify the Docker volume mapping points to the correct host path and that the container path matches your configuration. A typo in the bind mount silently gives the container an empty or wrong directory. Also confirm the document store directory is writable by the same UID/GID. Run `docker exec -it <container> touch /usr/src/paperless/media/testfile`. If this fails, adjust ownership on the host media directory the same way.

## Verification test
Place a small PDF into the host import folder. Watch the container logs with `docker logs -f <container>`. Within a minute, the file should move out of the import folder and appear in the document store. If it stays put and logs show permission errors, recheck the numeric IDs.

## Rollback note
If changing ownership breaks another service sharing that folder, revert with your recorded original owner and group, then use a dedicated import directory for Paperless-ngx instead.

If the checks still fail, [ask for help](/#consult) with your `id` output and mount configuration.
