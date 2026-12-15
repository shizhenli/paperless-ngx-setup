---
title: "Paperless-ngx Watched Import Folder Ignored: A Docker Volume Detection Fix"
description: "Files in your Paperless-ngx watched import folder are ignored? Diagnose Docker volume detection with a simple in-container test and restore automatic imports."
seo_title: "Paperless-ngx Import Folder Not Detected in Docker: Volume Fix"
seo_description: "Files in your Paperless-ngx watched import folder are ignored? Diagnose Docker volume detection with a simple in-container test and restore automatic imports."
keywords:
  - "paperless ngx import folder not detected"
date: 2026-12-15T09:05:14+08:00
publishDate: 2026-12-15T09:05:14+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You placed files in the watched import folder, but Paperless-ngx ignores them and the folder never appears as detected.

## Confirm the container sees the mount

Open a shell in the Paperless-ngx container:

```bash
docker exec -it paperless-ngx sh
```

List the import path from your compose file, for example `/usr/src/paperless/consume`. If the directory is missing or empty while the host folder contains files, the volume mapping is wrong. Check `docker-compose.yml`: the host path must be on the left of the colon and the container path on the right, and both must match the `PAPERLESS_CONSUME_DIR` setting. A typo in either path is the most common reason the **paperless ngx import folder not detected** state persists.

## Check permissions and ownership

Inside the container, run `ls -ln` on the import directory. The files should be readable by the user Paperless runs as, usually UID 1000. If they are owned by root with restrictive permissions, the consumer cannot read them. Adjust ownership on the host with `chown -R 1000:1000 /your/import/folder`, then restart the container.

## Verification test

Create a small text file directly inside the host import folder. Watch the container logs with `docker logs -f paperless-ngx`. Within a minute, the consumer should log that it found and processed the file, and the document should appear in the web UI. If nothing appears, the watcher is not seeing the mount.

## Rollback note

If you changed volume paths or permissions and imports stop entirely, revert the compose file to its previous mapping, run `docker compose up -d`, and confirm existing documents still load before retrying.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

If the folder still is not detected after these checks, [Ask for help](/#consult) with your compose file and container logs.
