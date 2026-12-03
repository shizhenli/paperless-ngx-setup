---
title: "Paperless-ngx Duplicate Documents on Re-import: Restore Deduplication"
description: "Troubleshoot Paperless-ngx duplicate documents on re-import in Docker with a watched volume. Check checksums, consumer settings, and verify deduplication."
seo_title: "Paperless-ngx Duplicate Documents: Fix Re-import Duplication"
seo_description: "Troubleshoot Paperless-ngx duplicate documents on re-import in Docker with a watched volume. Check checksums, consumer settings, and verify deduplication."
keywords:
  - "paperless ngx duplicate documents"
date: 2026-11-28T22:16:04+08:00
lastmod: 2026-11-29T21:35:58+08:00
publishDate: 2026-11-28T22:16:04+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You re-import a file into your Dockerized Paperless-ngx watched volume and end up with two records instead of one, so you need to restore the expected deduplication behavior.

## Check the document checksum

Open the duplicate records in Paperless-ngx and compare their checksums. Byte-identical files can legitimately produce a second document: Paperless-ngx v3 allows duplicate documents by default. Do not treat every duplicate as a broken deduplication feature. Check your exact version and its duplicate handling before changing settings; distinguish a normal duplicate from a warning or a rejected import. If the checksums differ, the files are not byte-identical and deduplication will not consider them the same document.

## Inspect consumer settings

In the Paperless-ngx configuration, confirm that duplicate detection is enabled. Look for the environment variable or config setting that controls duplicate checking and ensure it is not disabled. In Docker, check your compose file or .env for any override that turns off duplicate detection. Also verify the watched volume path is correct and that the consumer is not processing the same file through two different import paths, such as both the consume folder and a mail rule.

## Verify with a controlled test

Use a copy of a test document, not an original. Import it, then import the same copy again and read the consumer log. In v3, a second record may be expected behavior; if your configuration is set to reject duplicates, the duplicate input is removed from the consumption directory, so keep the test copy outside that directory. Verify the version, setting, and log message before deciding that deduplication is broken.

## Rollback and recovery

If you changed settings, revert them one at a time and retest. To clean up existing duplicates, confirm which record is authoritative before deleting anything. For persistent **paperless ngx duplicate documents**, include the Paperless-ngx version, the exact duplicate setting, the consumer log, and whether the input remained in the consume directory in your request.

Official references: [Paperless-ngx duplicate handling changes](https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/migration-v3.md#duplicate-handling-changes) and [duplicate document behavior](https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/usage.md#duplicate-documents).

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult) with your compose file and logs.
