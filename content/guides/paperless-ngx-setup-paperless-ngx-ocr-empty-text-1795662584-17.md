---
title: "Paperless-ngx OCR Empty Text: Diagnose the Watched Import Volume"
description: "Troubleshoot Paperless-ngx OCR producing empty text when importing from a Docker watched volume. Check file permissions, OCR language, and verify with a controlled test."
seo_title: "Paperless-ngx OCR Empty Text: Fix Empty Text Layer from Watched Import"
seo_description: "Troubleshoot Paperless-ngx OCR producing empty text when importing from a Docker watched volume. Check file permissions, OCR language, and verify with a controlled test."
keywords:
  - "paperless ngx ocr empty text"
date: 2026-12-03T11:04:55+08:00
publishDate: 2026-12-03T11:04:55+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You've set up Paperless-ngx in Docker with a watched import volume, but the PDF arrives with an empty or unsearchable text layer, and you're stuck before running a controlled diagnosis.

## Confirm the file is actually reaching the consumer

Open a shell in the Paperless container and list the consume directory. If the PDF is missing, the volume mount is wrong, not OCR. Check that the host path and container path match exactly in your compose file, and that the file appears after you drop it in. If it appears then disappears, the consumer picked it up.

## Check permissions and OCR language

Inside the container, run `ls -l` on the consumed file. The user running Paperless (often UID 1000) must be able to read it. If permissions look wrong, fix ownership on the host, then re-drop the file. Next, confirm your OCR language pack is installed. A missing language causes OCR to return nothing. Check `PAPERLESS_OCR_LANGUAGE` in your environment; if it's set to a language not installed, set it to `eng` for a test.

## Run a controlled verification test

Create a simple one-page PDF with clear typed text, drop it into the watched volume, and wait for import. Open the document in Paperless and try to select the text. If the text is selectable, your original file was likely a pure image with poor quality. If it's still empty, run `tesseract --version` inside the container to confirm OCR is present. Then run `pdftotext` on the original file; if that returns nothing, the PDF has no text layer and OCR must do the work.

## Rollback and recovery

If a test change breaks imports, revert the environment variable and restart the container. Re-import the original file after fixing permissions or language. For deeper diagnosis of **paperless ngx ocr empty text**,

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult).
