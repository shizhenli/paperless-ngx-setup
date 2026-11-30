---
title: "Paperless-ngx PDF Not Indexed: Why the Text Layer Stays Empty and How to Fix It"
description: "Troubleshoot Paperless-ngx when a PDF imports but its text layer is empty or unsearchable. Check OCR language, file permissions, and run a verification test to restore indexing."
seo_title: "Paperless-ngx PDF Not Indexed: Empty Text Layer Fix"
seo_description: "Troubleshoot Paperless-ngx when a PDF imports but its text layer is empty or unsearchable. Check OCR language, file permissions, and run a verification test to restore indexing."
keywords:
  - "paperless ngx pdf not indexed"
date: 2026-11-30T09:04:44+08:00
publishDate: 2026-11-30T09:04:44+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You imported a PDF into Paperless-ngx via a watched Docker volume, but the document opens with no selectable text and search returns nothing, leaving you stuck before you can confirm whether OCR ran at all. This is a common **paperless ngx pdf not indexed** symptom, and it usually points to a mismatch between what the consumer expects and what the file actually contains.

## First checks and exact interpretation

1. Open the document in Paperless-ngx and look at the OCR output field. If it is blank, OCR either did not run or produced no text. If it contains garbled characters, the language pack is wrong.
2. Exec into the container: `docker exec -it paperless-ngx bash`. Run `tesseract --list-langs`. If your PDF's language is missing, install the matching `tesseract-ocr-<lang>` package in the image or set `PAPERLESS_OCR_LANGUAGE` to an available code.
3. Check the file permissions on the watched volume: `ls -l /usr/src/paperless/consume`. Files must be readable by the `paperless` user (UID 1000 by default). If they are owned by root with mode 600, the consumer cannot read them and will skip OCR silently.
4. Confirm the PDF is not image-only with a corrupt text layer. Run `pdftotext sample.pdf -` on the host. If it outputs nothing, OCR is required; if it errors, the PDF is damaged and must be re-exported.

## Verification test

Place a known scanned PDF into the consume folder, wait for the consumer to finish, then search for a word you can see in the image. If the result appears, indexing is restored. If the OCR output field remains empty, inspect the consumer logs: `docker logs paperless-ngx 2>&1 | grep -i ocr`.

## Rollback and recovery

Before changing environment variables, back up `docker-compose.yml` and the `data` volume. If a language change breaks consumption, revert `PAPERLESS_OCR_LANGUAGE` and restart the container. For persistent failures,

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult) with your logs and compose file.
