---
title: "Paperless-ngx OCR Empty Text: Diagnose the Missing Text Layer"
description: "Trace why Paperless-ngx stores a document with no OCR text: check the archive file, OCRmyPDF output, language packs, and task logs, then repair and verify."
seo_title: "Paperless-ngx OCR Empty Text: Find the Missing Text Layer"
seo_description: "Trace why Paperless-ngx stores a document with no OCR text: check the archive file, OCRmyPDF output, language packs, and task logs, then repair and verify."
keywords:
  - "paperless ngx ocr empty text"
date: "2026-11-15T18:51:33+08:00"
publishDate: "2026-11-15T18:51:33+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

A document lands in Paperless-ngx, the thumbnail looks fine, but searching for a word you can see on the page returns nothing. The stored archive copy has no text layer, which almost always means OCRmyPDF either never ran, ran against a file it could not read, or wrote its output somewhere other than the archive path Paperless-ngx indexes. When you see **paperless ngx ocr empty text**, confirm that diagnosis before you change any configuration.

## Quick triage: match the signal to the cause

Start by narrowing the failure to one of four places: the source file, the OCR step, the language data, or the archive storage. The table below maps the most common signals to the first thing worth checking.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Document exists, preview renders, search finds nothing | OCR never produced text, or text was not indexed | Open the archived PDF and try selecting text in it |
| Task log shows OCR finished but text is empty | Source is an image-only scan with no readable glyphs, or wrong language pack | Run `ocrmypdf` manually on the original file |
| Task log shows an OCR error or non-zero exit | Missing Tesseract language data or unreadable/corrupt input | Check `PAPERLESS_OCR_LANGUAGE` against installed `tessdata` |
| Text appears in the archive but search still misses it | Index not updated, or the document was consumed before OCR completed | Confirm the document's `content` field is populated in the admin |
| Only some documents fail, others are fine | Mixed sources: born-digital PDFs pass through, scans fail | Compare a failing file with a working one using `pdffonts` |

## Confirm the archive really has no text

The fastest check is on the stored file itself, not on the original you dropped into the consume folder. Paperless-ngx keeps the processed copy under the media directory, usually `/usr/src/paperless/media/documents/archive/` inside the container. Copy the file out and inspect it.

```bash
# List recent archive files and find the one you are testing
docker compose exec webserver ls -lt /usr/src/paperless/media/documents/archive/ | head

# Copy it to the host for inspection
docker compose cp webserver:/usr/src/paperless/media/documents/archive/0000123.pdf ./check.pdf

# Does it contain any extractable text?
pdftotext ./check.pdf - | head -40

# Is there an OCR text layer at all?
pdffonts ./check.pdf
```

If `pdftotext` prints nothing and `pdffonts` shows no embedded font, the archive copy is image-only. That confirms the problem is upstream of search: OCR did not write a text layer. If `pdftotext` does return text, the file is fine and the issue is indexing or the `content` field, which is a different repair.

## Read the task log and reproduce OCR by hand

The consume pipeline records what happened to each file. Open the Paperless-ngx web UI, go to **Tasks** (or **Settings → Tasks** depending on your version), and find the entry for the failing document. Expand it and read the full output, not just the status badge. A status of "Success" with an empty result is a different problem from a non-zero exit code.

For a definitive answer, run OCRmyPDF yourself against the original file with the same options Paperless-ngx uses. Check your compose file or `.env` for `PAPERLESS_OCR_LANGUAGE`, `PAPERLESS_OCR_MODE`, and `PAPERLESS_OCR_OUTPUT_TYPE`, then replicate them.

```bash
# Run OCR the way the consumer would, into a scratch file
docker compose exec webserver ocrmypdf \
  --language eng \
  --output-type pdf \
  /usr/src/paperless/consume/original-scan.pdf \
  /tmp/ocr-test.pdf

# Inspect the result
pdftotext /tmp/ocr-test.pdf - | head -40
```

If this manual run produces text, the OCR engine works and the fault is in how Paperless-ngx invoked it or where it stored the result. If it produces nothing or errors out, the fault is in the input file or the language data. Common error text to look for includes `Tesseract failed`, `Unsupported image format`, and `Language 'xyz' not found`.

## Check language packs and image quality

A missing Tesseract language pack is the single most frequent cause of an empty text layer on a fresh install. Paperless-ngx ships with English by default; requesting `deu` or `fra` without installing the corresponding `tessdata` package produces an OCR run that completes but writes no text.

```bash
# List installed language data inside the container
docker compose exec webserver tesseract --list-langs
```

If the language you configured in `PAPERLESS_OCR_LANGUAGE` is absent, install it (for Debian-based images, `apt-get install tesseract-ocr-deu`) or switch the setting to a language that is present. After changing either, restart the consumer so the new environment is picked up.

Image quality matters too. A 72 DPI scan of faint handwriting will produce an empty or near-empty text layer even with correct settings. Check the source resolution with `pdfimages -list` or `identify` on the extracted page image. If the scan is below roughly 200 DPI, re-scan at a higher resolution rather than tuning OCR flags; no amount of `--deskew` or `--rotate-pages` recovers text that was never captured.

## Repair safely, then verify

Before changing anything, back up the database and the media directory so you can roll back. A simple approach is to stop the stack, copy `media/` and the Postgres data volume, then restart.

```bash
docker compose down
tar czf paperless-backup-$(date +%F).tar.gz media/ docker-compose.yml .env
# If using the bundled Postgres, also dump the database
docker compose up -d db
docker compose exec db pg_dump -U paperless paperless > paperless-db-$(date +%F).sql
docker compose up -d
```

With the backup in place, apply the smallest fix that matches your diagnosis:

1. **Missing language pack** — install the `tessdata` package, confirm with `tesseract --list-langs`, then restart the consumer.
2. **Wrong OCR mode** — if `PAPERLESS_OCR_MODE` is set to `skip` or `skip_noarchive`, image-only PDFs will pass through untouched. Set it to `redo` or `force` for scanned sources.
3. **Corrupt or unreadable input** — re-export the original from the source system and drop it into the consume folder again.
4. **Archive path mismatch** — confirm `PAPERLESS_MEDIA_ROOT` and the archive subdirectory are writable by the consumer user. Permission problems here are covered in [Paperless-ngx Docker Volume Permission: Fix Denied Upload and Import Access](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/).

After the fix, re-consume the failing document. The verification pass condition is concrete: open the document in the UI, confirm the **Content** panel shows extracted text, then search for a distinctive word from the page and confirm the document appears in the results. If both pass, the text layer is present and indexed. If the content panel is populated but search still misses it, the index needs a rebuild rather than another OCR run.

To roll back, restore the tarball and database dump, then restart the stack. Because OCR changes only affect newly consumed files, restoring the backup returns you to the exact prior state without losing documents.

## When the failure is not OCR at all

If the archive copy has text but the document never appears in search, the problem is downstream. Check whether the file was consumed at all by reviewing the queue and task history; a document stuck mid-consume will have no archive copy yet. The guide on [Paperless-ngx Document Stuck in Consume: Diagnose the Queue Before It Clears](/guides/paperless-ngx-setup-paperless-ngx-document-stuck-in-consum-1794645801-6/) covers that path. If the file never entered the pipeline, see [Paperless-ngx Import Folder Not Detected: Fix the Watched Volume](/guides/paperless-ngx-setup-paperless-ngx-import-folder-not-detect-1794645776-1/). For a full walkthrough of reading consume paths and task logs, the [Paperless-ngx import and OCR failure guide](/guides/paperless-ngx-setup/) is the starting point.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## FAQ

### Why does Paperless-ngx show a document but no text when I search?

The archive copy has no text layer, so there is nothing to index. Confirm with `pdftotext` on the stored file; if it returns nothing, OCR did not run or did not produce output. Check the task log and run `ocrmypdf` manually to isolate whether the fault is the input file or the configuration.

### Can I fix an empty text layer without re-importing the document?

Yes, in most cases. Run OCRmyPDF manually against the archived file, replace it in the archive directory, then trigger a re-index from the admin or management command. Re-importing is simpler and safer if you still have the original, and it avoids overwriting a file the database already references.

### Which OCR mode should I use for scanned PDFs?

Use `redo` or `force` for image-only scans so Paperless-ngx always runs OCR. The `skip` and `skip_noarchive` modes intentionally leave files without a text layer untouched, which is correct for born-digital PDFs but wrong for scans. Set `PAPERLESS_OCR_MODE` accordingly and restart the consumer.

### Why does OCR work for some documents but not others?

Mixed sources are the usual reason. Born-digital PDFs already contain text and pass through quickly; low-resolution or faint scans fail silently. Compare a working file and a failing file with `pdffonts` and `pdfimages -list` to see the difference in resolution and embedded fonts.

## Getting help with a stubborn environment

If you have confirmed the archive has no text, the language packs are present, and a manual `ocrmypdf` run still fails, the problem is likely in the container image, volume permissions, or a non-standard deployment. The [diagnostic kit](/diagnostic-kit/) collects the logs and configuration needed to pinpoint it, and you can [book a consultation](/#consult) if you want a second pair of eyes on the setup.
