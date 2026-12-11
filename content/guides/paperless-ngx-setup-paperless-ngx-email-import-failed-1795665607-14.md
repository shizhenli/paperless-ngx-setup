---
title: "Paperless-ngx Email Import Failed: Why Your Mail Rule Runs but Nothing Arrives"
description: "Diagnose a Paperless-ngx email import failure where the mail rule runs but messages or attachments never reach the inbox, with exact checks and a verification test."
seo_title: "Paperless-ngx Email Import Failed: Fix a Mail Rule That Runs but Delivers Nothing"
seo_description: "Diagnose a Paperless-ngx email import failure where the mail rule runs but messages or attachments never reach the inbox, with exact checks and a verification test."
keywords:
  - "paperless ngx email import failed"
date: 2026-12-11T09:05:14+08:00
publishDate: 2026-12-11T09:05:14+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You set up a mail rule in Paperless-ngx, the rule appears to run, yet no messages or attachments ever land in your inbox, leaving you stuck at the email import fails step without a controlled diagnosis.

## Start with the rule's own log output

Open the Paperless-ngx logs and look for the mail rule execution lines. A rule that runs but imports nothing usually logs a fetch count of zero, an authentication warning, or a filter mismatch. If the log shows zero messages fetched, the problem is upstream of Paperless-ngx: the IMAP folder, credentials, or server settings. If it shows messages fetched but none consumed, the rule's filter or attachment handling is rejecting them.

## Check the exact filter and folder values

In the mail rule settings, confirm the folder name matches the server exactly, including case and leading characters. Verify the filter expression against a real subject or sender; a filter that is too strict silently discards every message. Confirm the rule is enabled and assigned to the correct account. Then check the account's IMAP host, port, and encryption against your provider's documentation.

## Verify with a controlled test

Send a single test email that matches the rule's filter exactly, with one small PDF attached. Watch the logs for the next rule run. A successful import logs the message as processed and the document appears in the inbox within one cycle. If the test message is fetched but not imported, the attachment type or size limit is the likely cause; if it is never fetched, revisit the folder and credentials.

## Rollback and recovery

Before changing filters or account settings, note the current values. If a change makes things worse, restore the previous rule configuration and re-run the test. This keeps your **paperless ngx email import failed** diagnosis reversible.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

If the logs stay silent after these checks, [ask for help](/#consult) with the rule settings and log excerpt.
