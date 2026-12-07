---
title: "Paperless-ngx Duplicate Documents on Re-import: Why the Same File Creates Two Records"
description: "Troubleshoot Paperless-ngx duplicate documents when the same file is imported twice from a watched Docker volume. Check checksums, task logs, and consumer settings to restore deduplication."
seo_title: "Paperless-ngx Duplicate Documents on Re-import: Why the Same File Creates Two Records"
seo_description: "Troubleshoot Paperless-ngx duplicate documents when the same file is imported twice from a watched Docker volume. Check checksums, task logs, and consumer settings to restore deduplication."
keywords:
  - "paperless ngx duplicate documents"
date: 2026-12-07T09:05:13+08:00
publishDate: 2026-12-07T09:05:13+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You re-import the same file into Paperless-ngx and end up with two records instead of one.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the duplicate is real
Open both documents and compare the original file checksums. In Paperless-ngx, the duplicate check compares the SHA-256 checksum of the incoming file against stored documents. If the checksums differ, the files are not byte-identical and deduplication will not trigger. Re-export or re-copy the source file and verify with `sha256sum` before placing it in the watched volume.

## Check the consumer task log
Run `docker compose logs -f webserver` and look for the consume task for the second import. A line like `Not consuming file: duplicate of document 123` means deduplication worked. If you see `Consuming file` for both imports, the checksum comparison did not match. This usually points to the file being modified between imports, such as a scanner rewriting metadata or a sync tool altering timestamps.

## Inspect consumer settings
In the admin interface, open the consumer configuration and confirm the duplicate detection option is enabled. If it was disabled, re-enable it and restart the webserver container. Also check that the watched volume is not being scanned by two separate consumer instances, which can race and import the same file twice.

## Verification test
Place one test PDF in the watched volume, wait for it to appear, then copy the exact same file back in. You should see one document and a duplicate-skip message in the log. If a second record appears, the checksum is changing in transit.

## Rollback and recovery
If duplicates already exist, delete the extra records from the UI; the original files remain in the media directory. Before changing consumer settings, note the current values so you can revert them. For hands-on diagnosis of your **paperless ngx duplicate documents** issue, [ask for help](/#consult).
