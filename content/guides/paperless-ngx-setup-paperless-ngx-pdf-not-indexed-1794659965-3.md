---
title: "Paperless-ngx PDF Not Indexed: Repair the Missing OCR Text Layer"
description: "Diagnose why a Paperless-ngx PDF imports but never appears in search, then rebuild the OCR text layer and verify the document is indexed."
seo_title: "Paperless-ngx PDF Not Indexed: Rebuild the Missing OCR Text Layer"
seo_description: "Diagnose why a Paperless-ngx PDF imports but never appears in search, then rebuild the OCR text layer and verify the document is indexed."
keywords:
  - "paperless ngx pdf not indexed"
date: "2026-11-16T08:04:05+08:00"
publishDate: "2026-11-16T08:04:05+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

A PDF that imports into Paperless-ngx but never shows up in search almost always has an empty or missing OCR text layer: the file was stored, but no searchable text was written to the document's content field. When **paperless ngx pdf not indexed** is the symptom you are chasing, the consumer either skipped OCR because the PDF already carried a text layer that is blank or image-only, or the OCR step failed and the document was saved without content. This guide walks through confirming which case you have, repairing it safely, and proving the index is populated.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Quick triage: which failure are you looking at?

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Document appears in the list, but searching a word you can see on the page returns nothing | Empty OCR text layer (content field blank) | Open the document detail view and check whether the content panel shows text |
| Task log shows `SUCCESS` but no text is searchable | OCR was skipped because the PDF reported an existing text layer | Run `pdftotext` on the original file to see what text is actually embedded |
| Task log shows `FAILURE` with an OCR or Tesseract error | OCR engine failed (missing language pack, corrupt page, memory limit) | Read the task log entry in the admin or the consumer container logs |
| Document never reaches the list at all | Consume pipeline stopped before OCR | Check the consume queue and consumer service state |
| Text exists in the detail view but search still misses it | Index not refreshed or search index mismatch | Confirm the document is indexed and re-run the index command |

## Confirm the text layer is actually empty

Start with the document itself, not the search box. Open Paperless-ngx, go to **Documents**, and select the affected file. In the detail view, the content panel should display the extracted text. If that panel is blank or shows only whitespace, the OCR text layer is empty and search has nothing to match.

Next, test the source file outside Paperless-ngx. Copy the original PDF out of the consume or media directory and run a text extraction against it:

```bash
# Extract embedded text from the original PDF
pdftotext -layout /path/to/original.pdf - | head -40

# Count characters of real text (0 or near-0 means image-only)
pdftotext /path/to/original.pdf - | tr -d '[:space:]' | wc -c
```

If the character count is zero or a handful of stray characters, the PDF is image-only and OCR is required. If `pdftotext` returns plenty of text but Paperless-ngx shows none, the problem is in the consume or OCR step rather than the file.

Now check the task log. In the Paperless-ngx admin, open **Tasks** and find the entry for that document. A `SUCCESS` status with an empty content field points to skipped OCR; a `FAILURE` status points to an OCR error. For container installs, the consumer logs are the fastest source:

```bash
docker compose logs --tail=200 webserver | grep -i -E "ocr|tesseract|consume"
docker compose logs --tail=200 consumer | grep -i -E "ocr|tesseract|consume"
```

Look for messages about missing language data, unreadable pages, or a document being consumed without OCR. If the file never reached OCR, the queue is the place to look; the guide on [diagnosing a document stuck in consume](/guides/paperless-ngx-setup-paperless-ngx-document-stuck-in-consum-1794645801-6/) covers that path.

## Decide between skipped OCR and failed OCR

These two cases need different repairs, so separate them before changing anything.

**Skipped OCR.** Paperless-ngx checks whether a PDF already has a text layer and, depending on configuration, may skip OCR when it believes text exists. A scanned PDF with a broken or invisible text layer can trigger this. The relevant settings live in `paperless.conf` or the environment variables passed to the container, typically `PAPERLESS_OCR_MODE` and `PAPERLESS_OCR_SKIP_ARCHIVE_FILE`. Setting `PAPERLESS_OCR_MODE=redo` forces OCR to run even when text is detected, which is the usual fix for a PDF that reports text but has none usable.

**Failed OCR.** If the task log shows a Tesseract or OCR error, the engine could not process the file. Common causes are a missing language pack, an unreadable or corrupt page, or a container memory limit. Confirm the OCR language is installed and matches `PAPERLESS_OCR_LANGUAGE`, then retry the document. If the failure is page-specific, the source PDF may need repair before re-import.

For a broader walk through the consume path and task log, see [Paperless-ngx Import or OCR Fails: Read the Consume Path and Task Log](/guides/paperless-ngx-setup/).

## Safe repair steps

Back up before you change configuration or re-run OCR. At minimum, copy the database and the media directory so you can restore the previous state:

```bash
# Example backup of the Paperless-ngx data directory
tar -czf paperless-backup-$(date +%F).tar.gz /path/to/paperless/data /path/to/paperless/media
```

1. **Set OCR mode to redo.** Add or update `PAPERLESS_OCR_MODE=redo` in `paperless.conf` or the container environment, then restart the stack with `docker compose up -d`.
2. **Re-run OCR on the affected document.** In the admin, open the document and use the **Re-run OCR** action, or trigger it from the document detail view. This regenerates the text layer without re-importing the file.
3. **If re-run OCR is unavailable or fails,** delete the document and re-import the original PDF from the consume directory. Confirm the file is readable and not corrupt first.
4. **Watch the task log** for the new entry and confirm it reports success with a populated content field.

If the consumer is not picking up work at all, restart it cleanly using the steps in [Paperless-ngx Consumer Service Restart: Clear a Stuck Consume Queue Safely](/guides/paperless-ngx-setup-paperless-ngx-consumer-service-restart-1794659961-2/).

## Verification pass condition

A repair is complete only when all of these hold:

- The document detail view shows readable text in the content panel.
- Searching for a distinctive word from the page returns the document in results.
- The task log entry for the document shows `SUCCESS` with no OCR error.
- `pdftotext` on the stored archive file returns the expected text.

If the content panel is populated but search still misses the document, the search index needs refreshing. Run the index command from the container:

```bash
docker compose exec webserver python3 manage.py document_index reindex
```

Then repeat the search check. If search still fails, confirm the document is marked as indexed and that no filters are excluding it.

## Rollback if the repair makes things worse

If re-running OCR produces garbled text or the document disappears, restore from the backup taken earlier:

```bash
tar -xzf paperless-backup-YYYY-MM-DD.tar.gz -C /
```

Then restart the stack. Revert any `paperless.conf` change you made, such as removing `PAPERLESS_OCR_MODE=redo`, and restart again. Restoring the database and media directory returns the document to its previous state; you can then retry with a narrower change, such as fixing the language pack first.

## FAQ

### Why does my scanned PDF import but never appear in search?

Because the OCR text layer is empty. Paperless-ngx stores the file but search matches only against extracted text. If OCR was skipped or failed, the content field stays blank and the document is effectively invisible to search until OCR is re-run.

### How do I force Paperless-ngx to OCR a PDF that already has a text layer?

Set `PAPERLESS_OCR_MODE=redo` in `paperless.conf` or the container environment and restart. This tells the consumer to run OCR even when a text layer is detected, which fixes PDFs whose embedded text is blank or unusable.

### Can I re-run OCR without deleting and re-importing the document?

Yes. Use the **Re-run OCR** action on the document in the admin or detail view. This regenerates the text layer in place. If the action fails, delete the document and re-import the original file after confirming it is readable.

### The content panel shows text but search still returns nothing. What now?

Refresh the search index with `python3 manage.py document_index reindex` inside the webserver container, then search again. If results are still missing, confirm the document is marked indexed and that no active filters or tags are hiding it.

## When to escalate

If OCR keeps failing across multiple documents, the problem is usually environmental: a missing language pack, a memory limit in the container, or a permission issue on the media volume. Check the [Docker volume permission guide](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/) if files cannot be written, and use the [diagnostic kit](/diagnostic-kit/) for complex environments where logs and configuration need a structured review. If you want help interpreting the results, you can [book a consultation](/#consult).
