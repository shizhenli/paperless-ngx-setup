---
title: "Paperless-ngx PDF Not Indexed: Empty Text Layer After Import"
description: "Troubleshoot Paperless-ngx when a PDF imports but its text layer is empty or unsearchable in Docker with a watched volume. Step-by-step checks and verification."
seo_title: "Paperless-ngx PDF Not Indexed: Fix Empty Text Layer in Docker"
seo_description: "Troubleshoot Paperless-ngx when a PDF imports but its text layer is empty or unsearchable in Docker with a watched volume. Step-by-step checks and verification."
keywords:
  - "paperless ngx pdf not indexed"
date: 2026-12-09T09:05:06+08:00
publishDate: 2026-12-09T09:05:06+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You've imported a PDF into Paperless-ngx, but the document shows no searchable text—likely stuck at the OCR step before a controlled diagnosis.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Check the OCR Output
First, confirm whether OCR actually ran. Open the document in Paperless-ngx and look at the text layer. If it's blank, the OCR process either failed or produced empty output. Next, inspect the Docker container logs for the consumer:

```
docker logs <consumer_container_name> --tail 100
```

Look for lines mentioning OCR, Tesseract, or "empty document." If you see errors like "Unable to process" or "No text found," that's your clue. Also, verify the original PDF has a text layer by opening it in a PDF viewer and trying to select text. If the PDF is image-only, OCR is required—but it should still produce text if configured correctly.

## Verify Tesseract and Language Data
Paperless-ngx relies on Tesseract for OCR. Inside the container, run:

```
docker exec -it <consumer_container_name> tesseract --list-langs
```

Ensure the required language packs (e.g., eng) are installed. If missing, OCR will fail silently or produce empty output. Additionally, check that the OCR language setting in Paperless-ngx matches an installed pack.

## Test with a Known-Good PDF
Create a simple test: take a scanned PDF with clear text, place it in the watched volume, and wait for import. Then check if the text layer populates. If it does, the issue is specific to the original PDF (e.g., poor scan quality or unusual encoding). If not, the problem is systemic—review OCR settings and container resources.

## Rollback and Recovery
If you recently changed OCR settings or updated the container, revert to a previous configuration. Restart the consumer container and re-import the PDF. For persistent issues, consider re-running OCR on the document via the web interface (if available) or using the manage.py command.

If these steps don't resolve your **paperless ngx pdf not indexed** issue, [ask for help](/#consult) for a deeper diagnosis.
