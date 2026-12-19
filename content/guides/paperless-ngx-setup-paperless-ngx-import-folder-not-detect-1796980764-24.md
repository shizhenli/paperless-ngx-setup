---
title: "Watched Import Folder Ignored: Diagnosing Docker Volume Detection"
description: "Files placed in the watched import folder are ignored by Paperless-ngx in Docker. Diagnose volume mount detection with exact checks, a verification test, and rollback steps."
seo_title: "Paperless-ngx Import Folder Not Detected in Docker: Volume Mount Diagnosis"
seo_description: "Files placed in the watched import folder are ignored by Paperless-ngx in Docker. Diagnose volume mount detection with exact checks, a verification test, and rollback steps."
keywords:
  - "paperless ngx import folder not detected"
date: 2026-12-19T11:04:52+08:00
publishDate: 2026-12-19T11:04:52+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You placed files in the watched import folder, but Paperless-ngx in Docker never picks them up, and you are stuck before a controlled diagnosis is complete.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the container sees the mount

Run `docker inspect <container> --format '{{json .Mounts}}'` and look for your host import path mapped to the container path Paperless expects (commonly `/usr/src/paperless/consume`). If the host path is missing or points elsewhere, the container is watching an empty internal directory, which explains why the **paperless ngx import folder not detected** symptom appears. Also check `docker logs <container>` for consume-related warnings at startup.

## Verify permissions and file visibility

Inside the container, run `docker exec -it <container> ls -la /usr/src/paperless/consume`. Files must be listed and readable by the Paperless user (often UID 1000). If the listing is empty while files exist on the host, the mount is wrong or the host path is a different directory. If files appear but are owned by root with restrictive modes, adjust ownership on the host and restart the container.

## Verification test

Create a small text file on the host in the watched folder, then repeat the `ls` command inside the container. The file should appear within seconds. Watch `docker logs -f <container>` for a consume event. If the file appears but no event logs, the consumer service may be paused or misconfigured.

## Rollback and recovery

Before changing mounts or permissions, note the current `docker inspect` output and back up the compose file. If a change breaks startup, restore the previous volume mapping and restart. For persistent detection issues, [Ask for help](/#consult).
