---
title: "Paperless-ngx Document Stuck in Consume Queue: A Step-by-Step Diagnostic"
description: "A file remains in the consume queue and never becomes searchable. Follow these checks to diagnose and resolve a paperless ngx document stuck in consume."
seo_title: "Paperless-ngx Document Stuck in Consume Queue: Fix the Hang"
seo_description: "A file remains in the consume queue and never becomes searchable. Follow these checks to diagnose and resolve a paperless ngx document stuck in consume."
keywords:
  - "paperless ngx document stuck in consume"
date: 2026-12-12T09:06:47+08:00
publishDate: 2026-12-12T09:06:47+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You have a file sitting in the consume queue that never turns into a searchable document, and you want to know why. Let's walk through a controlled diagnosis.

## Check the consume directory and container logs

First, confirm the file is actually in the watched volume. Run `docker exec -it paperless-ngx ls -la /usr/src/paperless/consume` (adjust the container name and path). If the file is there, the watcher sees it but processing is failing. Next, check the logs: `docker logs paperless-ngx --tail 100`. Look for errors like "unsupported file format," "OCR failed," or permission denied. If you see a permission error, the container user cannot read the file. If you see an OCR error, the file may be corrupt or password-protected.

## Verify the consumer process is running

Run `docker exec -it paperless-ngx ps aux | grep consume`. You should see a process for the consumer. If nothing appears, the consumer service may have crashed or not started. Restart the container with `docker restart paperless-ngx` and watch the logs again. If the process starts but the file remains, the issue is likely file-specific.

## Test with a known-good file

Copy a simple text-based PDF into the consume folder. If that file processes successfully, the original file is the problem. If it also hangs, the consumer itself is broken. In that case, check disk space with `df -h` and ensure the consume volume is writable.

## Recovery note

If you need to clear the queue, stop the container, move the stuck file out of the consume folder, and restart. This prevents repeated failed attempts. For persistent issues, [Ask for help](/#consult) before deleting anything.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

A **paperless ngx document stuck in consume** is usually a permissions or file-format issue. Work through these checks in order, and you will isolate the cause.
