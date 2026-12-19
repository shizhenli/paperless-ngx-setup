---
title: "Paperless-ngx OCR Not Working: Trace the Consume Path and Task Log"
description: "Trace a Paperless-ngx OCR failure from the consume folder through the task log, confirm the text layer, and roll back safely if a repair goes wrong."
seo_title: "Paperless-ngx OCR Not Working: Trace Consume Path and Task Log"
seo_description: "Trace a Paperless-ngx OCR failure from the consume folder through the task log, confirm the text layer, and roll back safely if a repair goes wrong."
keywords:
  - "paperless ngx ocr not working"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

When **paperless ngx ocr not working** shows up as a document that imports but has no searchable text, the cause is usually upstream of OCR itself: the file never reached the consumer, the consumer failed before the OCR step, or the OCR step ran and produced an empty text layer. The task log tells you which of those three happened, so read it before changing any configuration.

## Quick triage by symptom

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Document appears in the list but search finds nothing | OCR ran, text layer empty or missing | `document.content` in the shell, then the PDF text layer |
| File sits in consume folder, never imported | Consumer not running or volume not mounted | `docker compose ps` and the consume mount path |
| Task log shows `FAILURE` with a traceback | Missing OCR language pack or bad file | `docker compose logs webserver` and the task detail page |
| Task log shows `SUCCESS` but no text | Wrong OCR mode or image-only PDF | Document detail page, then `ocrmypdf` output |
| Import works for some files, fails for others | Permissions or unsupported file type | Ownership of the consume file and its extension |

## Read the consume path before touching OCR settings

Paperless-ngx processes files in a fixed order: a file lands in the consume directory, the consumer picks it up, the parser extracts or OCRs text, then the document is stored and indexed. A failure at any step looks the same from the search box, which is why the first diagnostic is always the path.

Confirm the consumer is running and the consume directory is the one you think it is:

```bash
docker compose ps
docker compose exec webserver ls -la /usr/src/paperless/consume
docker compose exec webserver ls -la /usr/src/paperless/media/documents/originals | tail
```

If files sit in the consume folder and never move, the consumer is not picking them up. Check that the host directory you drop files into is the same one mounted as `/usr/src/paperless/consume`. A mismatch here is the most common reason an import silently does nothing, and it is covered in detail in [Paperless-ngx Import Folder Not Detected: Fix the Watched Volume](/guides/paperless-ngx-setup-paperless-ngx-import-folder-not-detect-1794645776-1/).

If the consumer is running but files vanish without appearing in the document list, look at the task log next.

## Read the task log and reproduce the failure

The task log is the authoritative record. Open the Paperless-ngx web UI, go to **Tasks** in the left sidebar, and filter by status. Each entry has a detail view with the full traceback. For a faster read from the terminal:

```bash
docker compose logs --tail=200 webserver | grep -iE "consume|ocr|tesseract|error"
docker compose logs --tail=200 consumer | grep -iE "consume|ocr|tesseract|error"
```

The service name may be `consumer` or `celery` depending on your compose file; check `docker compose ps` for the actual name. Look for lines mentioning `ocrmypdf`, `tesseract`, or a Python traceback. A missing language pack shows up as a tesseract error about an unavailable traineddata file. A permissions error shows up as `PermissionError` on the consume path.

To reproduce a single failure without disturbing the queue, copy one problem file into the consume folder and watch the log in a second terminal:

```bash
docker compose logs -f consumer
```

Drop the file, watch the traceback, and note the exact step where it stops. That step determines the repair.

## Confirm whether the text layer is actually empty

A document can import cleanly and still have no searchable text. Check the stored content directly:

```bash
docker compose exec webserver python3 manage.py shell -c "
from documents.models import Document
d = Document.objects.order_by('-id').first()
print(repr(d.content[:500]))
"
```

An empty string or whitespace means OCR produced nothing usable. If the content is present but search still fails, the problem is indexing rather than OCR. The distinction matters because the fixes are different; see [Paperless-ngx OCR Produces an Empty Document: Diagnose the Text Layer](/guides/paperless-ngx-setup-paperless-ngx-ocr-empty-text-1794645797-5/) for the text-layer side and [Paperless-ngx PDF Not Indexed: Fix an Empty OCR Text Layer](/guides/paperless-ngx-setup-paperless-ngx-pdf-not-indexed-1794659965-3/) for the indexing side.

You can also inspect the original PDF's text layer outside Paperless-ngx:

```bash
pdftotext /path/to/original.pdf - | head -40
```

If `pdftotext` returns nothing, the source file has no text layer and OCR is genuinely required. If it returns text, Paperless-ngx should have picked it up, and the failure is in the parser or the OCR mode setting.

## Safe repair steps

Work through these in order and stop at the first one that changes the outcome.

1. **Verify the OCR language configuration.** In `docker-compose.yml` or your `.env`, check `PAPERLESS_OCR_LANGUAGE`. It must match a language pack installed in the image. A typo such as `eng+deu` when only English is installed causes every OCR task to fail.
2. **Check file ownership.** The consumer runs as the `paperless` user. Files dropped into the consume folder must be readable by that user. If they are not, fix ownership on the host directory rather than inside the container; the procedure is in [Paperless-ngx Docker Volume Permission: Fix Denied Upload and Import Access](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/).
3. **Confirm the OCR mode.** `PAPERLESS_OCR_MODE` controls whether OCR runs always, never, or only when needed. A value of `never` will import image-only PDFs with no text layer and no error.
4. **Restart the consumer after config changes.** Configuration is read at startup. A restart clears a stuck queue as well; the safe sequence is in [Paperless-ngx Consumer Service Restart: Clear a Stuck Consume Queue Safely](/guides/paperless-ngx-setup-paperless-ngx-consumer-service-restart-1794659961-2/).
5. **Re-run the failed document.** Move the original file back into the consume folder and watch the task log. Do not delete the failed document until the re-run succeeds.

### Verification pass condition

The repair is complete when a test file dropped into the consume folder produces a **Tasks** entry with status `SUCCESS`, the document detail page shows extracted text, and a search for a phrase that appears only in that file returns the document. All three must hold; a `SUCCESS` task with an empty content field is not a pass.

### Backup and rollback

Before changing configuration, copy your compose file and `.env`:

```bash
cp docker-compose.yml docker-compose.yml.bak
cp .env .env.bak
```

If a change makes things worse, restore both files, run `docker compose up -d`, and confirm the consumer starts cleanly. For data-level rollback, take a database backup first with `docker compose exec db pg_dump -U paperless paperless > backup.sql`. Restoring that dump returns the document table to its prior state, including any documents you imported during testing.

## FAQ

### Why does Paperless-ngx import a PDF but OCR finds no text?

The file imported successfully but the OCR step produced an empty text layer. Check `PAPERLESS_OCR_MODE` first; a value of `never` skips OCR entirely. If the mode is correct, inspect the original with `pdftotext` to confirm whether a text layer exists at all.

### Where is the Paperless-ngx OCR log?

OCR runs inside the consumer or celery worker, so the traceback appears in `docker compose logs consumer`. The web UI **Tasks** page shows the same failure with a fuller traceback and is easier to read for a single document.

### Can I re-run OCR on a document that already imported?

Yes. The document detail page has a redo action, and the management command `document_consumer` can reprocess a file. Move the original back into the consume folder if the redo action is unavailable in your version, and watch the task log for the new entry.

### Why does OCR work for some files and fail for others?

Mixed results usually point to file-specific causes: a missing language pack for a foreign-language scan, a corrupt PDF, or a file type the parser does not support. Compare a failing file with a working one using `pdftotext` and check the traceback for the specific parser error.

## When the failure is environmental

If the task log shows no error at all and files simply never move, the problem is outside Paperless-ngx: a mount that is not shared, a container that cannot see the host directory, or a storage backend that is read-only. Those cases need a look at the host, not the app. The [diagnostic kit](/diagnostic-kit/) covers the checks for complex Docker and NAS environments, and if you would rather walk through it with someone, you can [book a session](/#consult).

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

Once OCR is producing text again, keep an eye on duplicate handling during re-imports; the deduplication check is the next thing that tends to surprise people, and [Paperless-ngx Duplicate Documents on Re-import: Fix the Deduplication Check](/guides/paperless-ngx-setup-paperless-ngx-duplicate-documents-1794645793-4/) explains how to verify it before you reprocess a batch.
