---
title: "Paperless-ngx OCR Not Working: Fix Empty Text Layers from a Watched Import Volume"
description: "Troubleshoot Paperless-ngx OCR not working when Docker watched imports produce empty text layers. Check OCR settings, file permissions, and verify with a search test."
seo_title: "Paperless-ngx OCR Not Working? Fix Empty Text in Docker Watched Imports"
seo_description: "Troubleshoot Paperless-ngx OCR not working when Docker watched imports produce empty text layers. Check OCR settings, file permissions, and verify with a search test."
keywords:
  - "paperless ngx ocr not working"
date: 2026-12-19T09:05:19+08:00
publishDate: 2026-12-19T09:05:19+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You've set up Paperless-ngx in Docker with a watched import volume, but the PDFs arrive with empty or unsearchable text layers.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the OCR step actually ran

First, check the consume log for your document. In the Paperless-ngx UI, open the document and look at the history or the container logs (`docker logs <container>`). A successful OCR pass logs the OCR engine and page count. If you see no OCR entry, the consumer may have skipped OCR because the PDF already contains a text layer (even an empty one). In that case, enable "OCR" in the document's consume settings or set `PAPERLESS_OCR_MODE=force` in your environment and restart the container.

## Check the OCR language and image quality

If OCR ran but produced nothing, the source scan may be too low-resolution or the language pack missing. Verify `PAPERLESS_OCR_LANGUAGE` matches the document's language (e.g., `eng`). A missing Tesseract language pack causes silent empty output. Also confirm the PDF is not a vector-only file with no raster content; OCR needs a rendered image.

## Verify file permissions on the watched volume

The consumer runs as the `paperless` user inside the container. If the watched volume is mounted read-only or owned by root, OCR may read the file but fail to write the text layer. Run `docker exec -it <container> ls -l /usr/src/paperless/consume` and confirm the file is readable. Fix ownership with `chown -R 1000:1000` on the host volume, then re-import.

## Verification test

After adjusting settings, drop a fresh scanned PDF into the watched volume. Wait for consumption, then search for a word you know appears in the scan. If the result appears, OCR is working. If the text layer is still empty, this confirms **paperless ngx ocr not working** at the engine level.

## Rollback and recovery

If changes break imports, revert `PAPERLESS_OCR_MODE` to `auto` and restart. Your original PDFs remain in the consume or originals folder, so no data is lost. For deeper diagnosis, [Ask for help](/#consult).
