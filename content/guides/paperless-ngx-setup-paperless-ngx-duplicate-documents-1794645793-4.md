---
title: "Paperless-ngx Duplicate Documents on Re-import: Fix the Deduplication Check"
description: "Diagnose why Paperless-ngx re-imports the same file as a duplicate, check the checksum and consume logs, and repair the dedup path without data loss."
seo_title: "Paperless-ngx Duplicate Documents: Re-import Dedup Fix"
seo_description: "Diagnose why Paperless-ngx re-imports the same file as a duplicate, check the checksum and consume logs, and repair the dedup path without data loss."
keywords:
  - "paperless ngx duplicate documents"
date: "2026-11-14T19:32:27+08:00"
publishDate: "2026-11-14T19:32:27+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

Re-importing a file you already archived should be rejected by Paperless-ngx, but sometimes the same scan lands in the document list a second time. The most common root cause is that the incoming file's checksum no longer matches the stored document, usually because the file was re-saved, re-OCR'd, or delivered through a different path than the original. This guide walks through how **paperless ngx duplicate documents** checks actually work, how to confirm which side of the comparison is wrong, and how to repair it without deleting the wrong record.

## Quick triage: which duplicate signal are you seeing?

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Same PDF imported twice with identical filenames | Consume folder re-scanned after a restart, or a copy left in the watch directory | `docker compose logs consumer` for repeated `Consuming` lines on the same filename |
| Duplicate appears with a new document ID but no error | Checksum differs because the file was re-saved or re-OCR'd upstream | Compare `sha256sum` of the source file against the stored original in the media directory |
| Duplicate only from email or watched folder imports | Mail rule or watch script re-delivers the same attachment | Check the mail rule's `delete` setting and the watch folder's processed-file handling |
| Duplicate appears after a restore or migration | `duplicate_documents` setting changed, or the database was restored without the media tree | Inspect `PAPERLESS_CONSUMER_DELETE_DUPLICATES` and the `documents_document` checksum column |
| Duplicate created but original is missing | The original was deleted from the media directory, so the checksum lookup finds nothing | Verify the file exists under `media/documents/originals/` |

## How the deduplication check actually works

Paperless-ngx does not compare filenames or titles. When the consumer picks up a file, it computes a SHA-256 checksum of the raw bytes and queries the `documents_document` table for a matching `checksum` value. If a match exists and duplicate handling is enabled, the new file is discarded and the existing document is left untouched. If no match exists, a new document record is created.

That means a duplicate almost always means one of three things: the checksum genuinely changed, the lookup was skipped, or the original record is gone. The setting that controls the behavior is `PAPERLESS_CONSUMER_DELETE_DUPLICATES`, which defaults to `true` in recent releases. If it is set to `false`, duplicates are imported and you will see them accumulate.

## Diagnostic and reproduction steps

Start by confirming the consumer is running and reading the right directory. The consume folder is typically mounted at `/usr/src/paperless/consume` inside the container, mapped from a host path in your `docker-compose.yml`.

```bash
# Confirm the consumer container is up and check recent activity
docker compose ps
docker compose logs --tail=200 consumer

# Look for repeated consumption of the same filename
docker compose logs consumer | grep -i "consuming" | tail -50
```

Next, compare checksums directly. Pick a suspect duplicate and its original, then hash both files.

```bash
# Hash the source file still sitting in the consume or watch folder
sha256sum /path/to/consume/invoice-2024.pdf

# Hash the stored original inside the media tree
sha256sum /path/to/media/documents/originals/0000123.pdf
```

If the hashes differ, the file was modified between imports. Common causes are a scanner that re-saves with a new timestamp, an email client that re-encodes attachments, or a script that runs OCR before dropping the file into the watch folder. If the hashes match but a duplicate still appeared, the lookup was skipped, which points to the setting or a database issue.

You can also query the database directly to see what checksums are stored.

```bash
docker compose exec db psql -U paperless -d paperless \
  -c "SELECT id, title, checksum, created FROM documents_document ORDER BY created DESC LIMIT 20;"
```

If the duplicate rows have identical checksums, the dedup check was bypassed. If they differ, the source file changed. For a deeper look at why a file might be re-processed at all, see [Paperless-ngx Document Stuck in Consume: Diagnose the Queue Before It Clears](/guides/paperless-ngx-setup-paperless-ngx-document-stuck-in-consum-1794645801-6/).

## Safe repair steps

Before changing anything, take a backup of both the database and the media directory. A `pg_dump` plus a copy of `media/` is enough to roll back.

```bash
docker compose exec db pg_dump -U paperless paperless > backup-$(date +%F).sql
tar -czf media-backup-$(date +%F).tar.gz /path/to/media
```

Then work through the fixes in order:

1. **Confirm the setting.** Check `docker-compose.yml` or your `.env` for `PAPERLESS_CONSUMER_DELETE_DUPLICATES=true`. If it is `false`, set it to `true` and recreate the consumer container.
2. **Stop re-delivery at the source.** If duplicates come from email, check the mail rule's delete-after-consume option. If they come from a watched folder, make sure your script moves processed files out of the watch path. See [Paperless-ngx Email Import Failed: Diagnose the Mail Rule and Restore Delivery](/guides/paperless-ngx-setup-paperless-ngx-email-import-failed-1794645789-3/) for mail rule troubleshooting.
3. **Remove the duplicate record, not the original.** Delete the newer duplicate through the web UI (Documents → select duplicate → Delete). Keep the original that has the correct metadata and tags.
4. **Fix the source file if it was modified.** If a scanner or script is re-saving files, adjust it to preserve the original bytes, or accept that re-saved files will always look new to the checksum check.

**Verification pass condition:** after the fix, drop the same file into the consume folder again. The consumer log should show a duplicate-detected message and no new document should appear in the list. If a new document appears, the checksum still differs or the setting is still off.

**Rollback:** if something goes wrong, stop the stack, restore the database from your `pg_dump` file, and extract the media backup over the media directory. Then restart the stack and confirm the document count matches your pre-change state.

## FAQ

### Why does Paperless-ngx import the same PDF twice after I re-scan it?

Because the re-scan produces a new file with different bytes, so the SHA-256 checksum no longer matches the stored original. Paperless-ngx compares checksums, not filenames or titles, so a re-saved file is treated as a new document.

### Where is the duplicate detection setting in Paperless-ngx?

It is the `PAPERLESS_CONSUMER_DELETE_DUPLICATES` environment variable, set in your `docker-compose.yml` or `.env` file. It defaults to `true`. If it is set to `false`, duplicates are imported instead of discarded.

### Can I merge two duplicate documents in Paperless-ngx?

There is no built-in merge action. The practical approach is to keep the record with the correct metadata and tags, delete the duplicate, and re-upload the original file if you need to preserve a specific checksum.

### Why did duplicates appear only after a database restore?

If the database was restored without the matching media tree, or the checksum column was not preserved, the lookup finds no match and imports the file again. Verify the `checksum` values in `documents_document` and confirm the originals exist under `media/documents/originals/`.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

If the duplicate behavior persists after these checks, the issue is usually in how files reach the consume folder rather than in Paperless-ngx itself. For complex setups with multiple import paths, the [diagnostic kit](/diagnostic-kit/) walks through the full chain. You can also [request a consultation](/#consult) if you need help tracing a specific environment.
