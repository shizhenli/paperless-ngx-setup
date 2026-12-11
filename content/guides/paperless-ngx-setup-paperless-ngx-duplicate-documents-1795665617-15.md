---
title: "Paperless-ngx Duplicate Documents on Re-import: Stop the Second Copy"
description: "Docker watched volume re-imports the same file and creates two records. Check checksum settings, consumer logs, and deduplication to stop paperless ngx duplicate documents."
seo_title: "Paperless-ngx Duplicate Documents on Re-import: Fix It Fast"
seo_description: "Docker watched volume re-imports the same file and creates two records. Check checksum settings, consumer logs, and deduplication to stop paperless ngx duplicate documents."
keywords:
  - "paperless ngx duplicate documents"
date: 2026-12-11T11:04:51+08:00
publishDate: 2026-12-11T11:04:51+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You re-import a file from your Docker watched volume and Paperless-ngx creates a second record instead of recognizing the original.

## Confirm the duplicate is truly a re-import

Open both documents and compare the original filename, file size, and checksum shown in the document details. If the checksums match, the consumer should have skipped the second file. If they differ, the file was modified between imports and deduplication will not trigger.

## Check the consumer log for the skip message

Run `docker logs --tail 200 <consumer-container>` right after dropping the file. Look for a line stating the document already exists or that the checksum was found. If you see a successful consume line instead, the duplicate check is not running for that import path.

## Verify the duplicate detection setting

In Paperless-ngx, open Settings and confirm the duplicate detection option is enabled. Then inspect your Docker environment variables for any override that disables it. A common cause is a stale container that was not recreated after a configuration change, so restart the consumer with `docker compose up -d --force-recreate <consumer-service>`.

## Verification test

Copy one already-imported PDF into the watched volume again. Watch the consumer log. The expected result is a skip message and no new document record. If a second record appears, the checksum is not being read from the file, which points to a permissions or volume mount issue.

## Rollback and recovery

If duplicates were already created, delete the extra records from the UI and remove the corresponding files from the media directory only after confirming the originals are intact. Keep a backup of the database before bulk cleanup.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

For hands-on diagnosis of **paperless ngx duplicate documents**, [ask for help](/#consult).
