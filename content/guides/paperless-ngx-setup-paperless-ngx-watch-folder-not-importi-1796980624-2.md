---
title: "Paperless-ngx Watch Folder Not Importing: Confirm the Container Actually Sees Your Files"
description: "Files sit in the watched folder but Paperless-ngx ignores them. Check the container's view of the consume volume, permissions, and the consumer log to restore automatic imports."
seo_title: "Paperless-ngx Watch Folder Not Importing: Diagnose the Consume Volume"
seo_description: "Files sit in the watched folder but Paperless-ngx ignores them. Check the container's view of the consume volume, permissions, and the consumer log to restore automatic imports."
keywords:
  - "paperless ngx watch folder not importing"
date: 2026-12-12T11:06:42+08:00
publishDate: 2026-12-12T11:06:42+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You dropped files into the watched import folder, waited, and nothing appeared in Paperless-ngx, so you are stuck before any controlled diagnosis of the consume volume.

## Confirm the container sees the files

Open a shell in the Paperless container and list the consume directory exactly as Paperless sees it:

```
docker exec -it paperless-ngx ls -la /usr/src/paperless/consume
```

If your files are missing here, the host path is not mapped to that container path. Compare the left side of the volume mapping in your compose file with the folder you actually use on the host. If the files appear but are owned by root while the container runs as a non-root user, Paperless cannot read them; align the owner or group with the container user.

## Read the consumer log

```
docker logs paperless-ngx --tail 100
```

Look for lines mentioning consume, inotify, or permission denied. A permission error points to ownership; silence with no consume lines suggests the watcher is not pointed at that directory. This is the most common cause of **paperless ngx watch folder not importing**, and the log usually names it directly.

## Verification test

Create a small text file inside the host folder, then rerun the listing command above. If it appears in the container within a few seconds and the log shows a consume task, the watcher is working. Drop a real PDF and confirm it reaches the inbox.

## Rollback note

If a mapping change breaks startup, restore the previous volume line in your compose file and run `docker compose up -d` to return to the last working state before retrying.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

If the log stays silent after these checks, [Ask for help](/#consult) with the listing output and recent log lines.
