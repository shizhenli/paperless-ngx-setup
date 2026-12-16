---
title: "Paperless-ngx Document Stuck in Consume Queue: Diagnose Before It Clears"
description: "Troubleshoot a Paperless-ngx document stuck in the consume queue with Docker. Check container logs, permissions, and file integrity to restore processing."
seo_title: "Fix Paperless-ngx Document Stuck in Consume Queue (Docker)"
seo_description: "Troubleshoot a Paperless-ngx document stuck in the consume queue with Docker. Check container logs, permissions, and file integrity to restore processing."
keywords:
  - "paperless ngx document stuck in consume"
date: 2026-12-16T11:04:52+08:00
publishDate: 2026-12-16T11:04:52+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You've added a file to your watched import volume, but it remains in the consume queue and never becomes a searchable document, leaving you with a **paperless ngx document stuck in consume**.

## Check the consume container logs

First, identify the consume service name (often `webserver` or `consumer`). Run `docker compose logs --tail=50 <service_name>`. Look for errors like "Permission denied," "Unable to parse file," or "Unsupported file type." If you see a permission error, the container user cannot read the file. Verify the file's ownership matches the container's user (e.g., `1000:1000`). If the log shows a parsing error, the file may be corrupt or in an unsupported format.

## Verify file integrity and format

Run `file /path/to/import/file.pdf` on the host. If it reports "data" instead of "PDF document," the file is corrupt. Try opening it with a PDF viewer. Also, confirm the extension matches the actual type. Paperless-ngx supports PDF, PNG, JPG, TIFF, and plain text. Renaming a .docx to .pdf will cause a stuck queue.

## Test with a known-good file

Create a simple text file: `echo "test" > test.txt` and copy it to the import volume. Watch the logs. If test.txt processes successfully, the original file is the problem. If it also sticks, the issue is with the volume mount or container permissions. Check that the volume is mounted correctly in `docker-compose.yml` and that the host directory is readable by the container user.

## Rollback and recovery

If you need to clear the stuck queue, stop the containers, remove the problematic file from the consume directory, and restart. The queue will reset. For persistent issues, [Ask for help](/#consult) to diagnose your specific setup.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

After fixing permissions or replacing the file, reprocess by moving it out and back into the import volume. Verify the document appears in the web UI within a few minutes.
