---
title: "Paperless-ngx Permission Denied: Diagnose and Fix Docker Volume Access"
description: "Troubleshoot Paperless-ngx permission denied in Docker when the container cannot read the import volume or write the document store. Step-by-step checks and verification."
seo_title: "Paperless-ngx Permission Denied: Fix Docker Import Volume Access"
seo_description: "Troubleshoot Paperless-ngx permission denied in Docker when the container cannot read the import volume or write the document store. Step-by-step checks and verification."
keywords:
  - "paperless ngx permission denied"
date: 2026-12-10T11:03:02+08:00
publishDate: 2026-12-10T11:03:02+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You're running Paperless-ngx in Docker with a watched import volume, and uploads or volume access are denied before you can complete a controlled diagnosis.

## Confirm the container user and volume ownership

Open a shell in the container and check the user:

```
docker exec -it paperless-ngx id
```

You should see a UID and GID, often 1000. Next, on the host, inspect the import volume and document store:

```
ls -ln /path/to/import /path/to/media
```

The numeric owner and group must match the container user, and the import directory should be readable and executable by that user. If the owner is root or a different UID, the container cannot read the import volume or write the document store. That mismatch is the usual cause of **paperless ngx permission denied**.

## Fix ownership and permissions

Adjust ownership on the host to match the container user, for example:

```
sudo chown -R 1000:1000 /path/to/import /path/to/media
sudo chmod -R u+rwX /path/to/import /path/to/media
```

If you use a Docker Compose user override, confirm it matches these IDs. Avoid world-writable permissions; correct ownership is safer.

## Verification test

Place a small test file in the import volume, then watch the container logs:

```
docker logs -f paperless-ngx
```

Within the consume interval, the file should be read, processed, and moved to the document store. If the log shows a read or write error, recheck the numeric IDs with `ls -ln` and the container user with `id`.

## Rollback and recovery

If the change makes things worse, restore the previous ownership from your notes or backup, then restart the container. Keep a record of the original UID/GID before editing.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

If the checks still fail, [ask for help](/#consult) with the output of `id`, `ls -ln`, and the relevant log lines.
