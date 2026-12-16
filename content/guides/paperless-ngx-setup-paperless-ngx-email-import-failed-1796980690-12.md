---
title: "Paperless-ngx Email Import Failed: Check the Mail Rule Before You Touch Docker"
description: "A practical fix for when the Paperless-ngx mail rule runs but messages or attachments never reach the inbox in a Docker watched-volume setup."
seo_title: "Paperless-ngx Email Import Failed: Diagnose the Mail Rule"
seo_description: "A practical fix for when the Paperless-ngx mail rule runs but messages or attachments never reach the inbox in a Docker watched-volume setup."
keywords:
  - "paperless ngx email import failed"
date: 2026-12-16T09:05:12+08:00
publishDate: 2026-12-16T09:05:12+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You set up a mail rule in Paperless-ngx, the rule shows as active, yet no messages or attachments ever land in the inbox on your Docker watched-import volume.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## Confirm the rule is actually matching
Open the mail rule and check the filter fields: folder, subject, and sender. An empty or overly narrow filter can make the rule run but match nothing. Send one test message that exactly matches the subject and sender you configured. Then open the rule's logs or the container output and look for a match line. If you see the rule start but no message processed, the filter is the problem, not Docker.

## Check the attachment type
Paperless-ngx only imports supported file types. If your test email contains only an inline image or a signature logo, the rule may match but import nothing. Attach a plain PDF and send again. If the PDF imports, your original attachment type was unsupported.

## Verify the watched volume path
Inside the container, confirm the consume directory exists and is writable. A wrong path in the mail rule or a read-only mount will accept the match but drop the file. Run a shell in the container and list the directory. If the file appears briefly then disappears, permissions or the consume queue is the cause.

## Verification test
Send one PDF with a unique subject. Watch the container output for the rule match and the consume step. A successful import shows the document in the inbox within a minute. If nothing appears, note the exact log line where processing stops.

## Rollback note
If you changed the rule filter or volume path, revert to the last working values before retesting so you do not stack failures.

If the logs still show no clear cause for why your **paperless ngx email import failed**, [Ask for help](/#consult) with the rule settings and the last log lines.
