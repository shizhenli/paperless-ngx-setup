---
title: "Paperless-ngx Email Import Failed: Quick Checks to Restore Delivery"
description: "Troubleshoot Paperless-ngx email import failures in Docker: verify mail rule filters, check container logs, test IMAP connectivity, and recover safely."
seo_title: "Paperless-ngx Email Import Failed: Diagnose Mail Rule and Restore Delivery"
seo_description: "Troubleshoot Paperless-ngx email import failures in Docker: verify mail rule filters, check container logs, test IMAP connectivity, and recover safely."
keywords:
  - "paperless ngx email import failed"
date: 2026-12-06T11:04:49+08:00
publishDate: 2026-12-06T11:04:49+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

Your mail rule runs but messages or attachments never appear in Paperless-ngx, leaving you unsure whether the rule, the mailbox, or the container is at fault.

## Confirm the Rule Is Actually Matching
Open the mail rule and check its filter fields: folder, subject, from, and attachment type. A rule that runs but imports nothing usually has a filter that matches zero messages. Temporarily remove optional filters, keep only the folder, and save. Then send a test message with a PDF attachment to that folder. If the document appears, your original filter was too narrow; re-add conditions one at a time.

## Check the Container Logs for the Real Error
Run `docker compose logs -f webserver` and trigger the rule again. Look for lines containing imap, mail, or consume. A result like `LOGIN failed` means credentials or an app password are wrong. `No messages found` means the rule matched nothing. `Connection refused` points to a wrong host or port. Interpret the first error line, not later noise.

## Verify Mailbox Access Independently
From inside the container, test the mailbox with a simple IMAP client or check that the account allows IMAP and that the folder name matches exactly, including case. Many providers require an app-specific password. If authentication fails here, the **paperless ngx email import failed** condition is confirmed at the account level, not in Paperless.

## Verification Test
Send one email with a single PDF to the rule's folder, wait for the next poll interval, then check Documents for a new entry and confirm the log shows a successful consume. If it appears, the rule is fixed.

## Rollback Note
If changes make things worse, restore the previous rule filters and restart the webserver container. Keep a copy of working credentials before editing.

Still stuck after these checks?

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult).
