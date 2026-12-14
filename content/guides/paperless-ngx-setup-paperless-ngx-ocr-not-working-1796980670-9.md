---
title: "Paperless-ngx OCR Not Working: Empty Text Layer in Docker"
description: "Troubleshoot Paperless-ngx OCR not working in Docker: verify OCR language, Tesseract, and file permissions to fix empty text layers in imported PDFs."
seo_title: "Paperless-ngx OCR Not Working: Fix Empty Text Layer in Docker"
seo_description: "Troubleshoot Paperless-ngx OCR not working in Docker: verify OCR language, Tesseract, and file permissions to fix empty text layers in imported PDFs."
keywords:
  - "paperless ngx ocr not working"
date: 2026-12-14T11:04:51+08:00
publishDate: 2026-12-14T11:04:51+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You've set up Paperless-ngx in Docker with a watched import volume, but the PDF is imported and its text layer is empty or unsearchable—OCR isn't producing the expected text.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the OCR step actually ran

First, check the consume logs for the document. In your compose directory, run `docker compose logs --tail=200 webserver` and look for lines mentioning OCR or Tesseract. If you see no OCR attempt, the file may be treated as already having text. If you see an error like "Tesseract failed" or "OCRmyPDF returned non-zero," note the exact message—that's your diagnosis.

## Verify language data and Tesseract

Paperless-ngx relies on Tesseract language packs. If `PAPERLESS_OCR_LANGUAGE` is set to a language not installed in the container, OCR silently produces empty output. Check your environment: `docker compose exec webserver env | grep OCR`. Then confirm the language exists: `docker compose exec webserver tesseract --list-langs`. If your configured language is missing, install the matching `tesseract-ocr-<lang>` package in your image or change the variable to an available language, then restart the container.

## Check file permissions on the watched volume

The consumer runs as a specific user. If the PDF is readable but the OCR temp directory isn't writable, OCR can fail without obvious errors. Run `docker compose exec webserver ls -l /usr/src/paperless/consume` and confirm the file is readable by the container user. Also check `PAPERLESS_OCR_OUTPUT_TYPE`—an invalid value can cause empty output.

## Verification test

Place a known scanned PDF into the consume folder. After import, open the document and search for a word you know appears in the scan. If the search finds it, OCR worked. If not, re-check the logs for the specific Tesseract error.

## Rollback note

If a configuration change breaks imports, revert the environment variable and restart with `docker compose up -d`. Your original files remain in the consume or originals volume, so you can re-import safely. For deeper diagnosis of **paperless ngx ocr not working**, [Ask for help](/#consult).
