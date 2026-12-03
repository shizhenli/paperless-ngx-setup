---
title: "Paperless-ngx Duplicate Documents on Re-import: A Practical Fix"
description: "Troubleshoot Paperless-ngx duplicate documents on re-import in Docker. Check checksum storage, folder permissions, and verify deduplication with a test file."
seo_title: "Paperless-ngx Duplicate Documents on Re-import: Fix Deduplication"
seo_description: "Troubleshoot Paperless-ngx duplicate documents on re-import in Docker. Check checksum storage, folder permissions, and verify deduplication with a test file."
keywords:
  - "paperless ngx duplicate documents"
date: 2026-12-03T09:05:00+08:00
publishDate: 2026-12-03T09:05:00+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You're running Paperless-ngx in Docker with a watched import volume, and re-importing the same file creates a second record instead of being deduplicated.

## Check the checksum storage
Paperless-ngx deduplicates by comparing file checksums stored in its database. First, confirm the file's checksum is actually being saved. Run:

```bash
docker exec -it paperless-ngx python manage.py shell
```

Then in the shell:

```python
from documents.models import Document
for doc in Document.objects.filter(title__icontains='yourfilename'):
    print(doc.id, doc.checksum, doc.filename)
```

If checksum is empty or None, the import process isn't recording it. This often happens when the consume directory is mounted read-only or with incorrect permissions. Check your Docker volume mount: the consume folder must be writable by the container user (usually UID 1000). Run `docker exec -it paperless-ngx ls -la /usr/src/paperless/consume` and ensure the file appears with write access.

## Verify the duplicate detection setting
In Paperless-ngx, the setting `PAPERLESS_CONSUMER_DEDUPLICATE` (or similar) may be disabled. Check your `docker-compose.yml` or `.env` file for `PAPERLESS_CONSUMER_DEDUPLICATE=true`. If missing, add it and restart the container. Without this, the consumer won't compare checksums.

## Run a controlled verification test
Create a small text file, copy it to the consume folder, and wait for import. Then copy the same file again. Check the document list: you should see only one record. If two appear, the deduplication logic is still failing. Also inspect the consumer logs: `docker logs paperless-ngx --tail 50` and look for "Duplicate" or "checksum" messages.

## Rollback and recovery
If you've already created duplicates, delete the extra records manually via the web UI. Before making changes, back up your database and media folder. If the fix causes import failures, revert the environment variable and restart.

For persistent issues with **paperless ngx duplicate documents**,

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult) to diagnose your specific setup.
