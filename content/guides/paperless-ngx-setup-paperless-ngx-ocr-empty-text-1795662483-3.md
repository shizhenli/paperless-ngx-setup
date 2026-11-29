---
title: "Paperless-ngx OCR Empty Text: Is the PDF Actually Image-Only?"
description: "Fix Paperless-ngx OCR producing empty text by checking whether your PDF is image-only, verifying OCR language data, and testing with a known-good scan."
seo_title: "Paperless-ngx OCR Empty Text: Diagnose Image-Only PDFs"
seo_description: "Fix Paperless-ngx OCR producing empty text by checking whether your PDF is image-only, verifying OCR language data, and testing with a known-good scan."
keywords:
  - "paperless ngx ocr empty text"
date: 2026-11-29T09:04:14+08:00
publishDate: 2026-11-29T09:04:14+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You have a watched import volume in Docker, the PDF lands in Paperless-ngx, but the document opens with no selectable text and search finds nothing.

## Confirm the PDF has no text layer

Before blaming OCR, check the source file. On the Docker host, run `pdftotext yourfile.pdf -` against a copy from the watched volume. If it prints nothing, the PDF is image-only and OCR must supply the text. If it prints text, the problem is downstream in Paperless-ngx, not OCR.

## Check the OCR language pack

Paperless-ngx uses OCRmyPDF and Tesseract inside the container. Exec into the container with `docker exec -it paperless-ngx bash`, then run `tesseract --list-langs`. Confirm your configured language (often `eng`) appears. If the list is empty or missing your language, OCR cannot produce text and will silently return an empty layer. Set `PAPERLESS_OCR_LANGUAGE` to an installed language and restart the container.

## Inspect the consume log

Run `docker logs paperless-ngx --tail 100` right after importing a test file. Look for OCRmyPDF warnings such as missing language data or unsupported PDF features. A clean log with an empty result points back to the source file or language configuration.

## Verification test

Create a one-page PDF from a clear photo of printed text, drop it into the watched volume, and wait for consumption. Open the document and try selecting a word. If selection works, your **paperless ngx ocr empty text** symptom was file-specific. If it still fails, the container's OCR stack needs attention.

## Rollback note

If a configuration change makes things worse, restore your previous `docker-compose.yml` or environment file and restart. Keep the original PDFs in the watched volume until the test document imports correctly.

Still stuck after these checks?

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult).
