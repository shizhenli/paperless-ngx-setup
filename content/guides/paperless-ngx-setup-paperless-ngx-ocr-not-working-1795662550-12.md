---
title: "Paperless-ngx OCR Not Working: Empty Text After Docker Import"
description: "Fix Paperless-ngx OCR not working when a PDF imports but its text layer is empty. Step-by-step checks for Docker watched volumes and OCR configuration."
seo_title: "Paperless-ngx OCR Not Working: Empty Text After Docker Import"
seo_description: "Fix Paperless-ngx OCR not working when a PDF imports but its text layer is empty. Step-by-step checks for Docker watched volumes and OCR configuration."
keywords:
  - "paperless ngx ocr not working"
date: 2026-12-01T11:04:50+08:00
publishDate: 2026-12-01T11:04:50+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You import a PDF into Paperless-ngx running in Docker, but the document opens with no searchable text, and you are stuck before diagnosing why OCR produced an empty document.

## Check the OCR language and mode
Open the Paperless-ngx admin or your docker-compose environment. Confirm `PAPERLESS_OCR_LANGUAGE` is set to a language pack that exists in the container, such as `eng` for English. If it is blank or set to an unsupported value, OCR silently returns nothing. Also check `PAPERLESS_OCR_MODE`. The default `skip` will skip OCR if any text is detected, even a blank layer. Set it to `redo` temporarily to force a fresh OCR pass.

## Confirm the watched volume is readable
From the host, run `docker exec -it <container> ls -l /usr/src/paperless/consume`. The file should appear with read permissions for the container user. If it is missing or unreadable, the import may be copying a zero-byte or truncated file. Check that the host folder is mounted correctly and that the container user has execute permission on every parent directory.

## Inspect the original PDF
Run `pdftotext original.pdf -` on the host. If that returns empty text, the source is an image-only scan and OCR is required. If it returns text but Paperless-ngx stores none, the issue is in the consume pipeline, not the source file. This is the most common reason for **paperless ngx ocr not working** after a Docker import.

## Verification test
Place a known scanned PDF into the consume folder. Wait for the consume task to finish, then open the document and search for a word visible in the scan. A match confirms OCR is working. If the text layer is still empty, review the container logs with `docker logs <container> | grep -i ocr` for missing language data or Tesseract errors.

## Rollback and recovery
If forcing `redo` changes nothing, revert `PAPERLESS_OCR_MODE` to its previous value and restart the container. Keep the original PDFs until you confirm the text layer is correct. For guided diagnosis,

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult).
