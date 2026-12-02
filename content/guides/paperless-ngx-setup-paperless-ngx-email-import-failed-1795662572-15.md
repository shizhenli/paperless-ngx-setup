---
title: "Paperless-ngx Email Import Failed: Why the Mail Rule Runs but Nothing Arrives"
description: "Troubleshoot a Paperless-ngx email import that runs but never delivers messages or attachments. Check the mail rule, consumer logs, and Docker volume, then verify with a test email."
seo_title: "Paperless-ngx Email Import Failed: Fix Silent Mail Rule Delivery"
seo_description: "Troubleshoot a Paperless-ngx email import that runs but never delivers messages or attachments. Check the mail rule, consumer logs, and Docker volume, then verify with a test email."
keywords:
  - "paperless ngx email import failed"
date: 2026-12-02T11:04:43+08:00
publishDate: 2026-12-02T11:04:43+08:00
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

You set up a mail rule in Paperless-ngx running in Docker with a watched import volume, but the rule runs and messages or attachments never reach the inbox.

## Check the mail rule and consumer log

Open the mail rule and confirm it is enabled, the account credentials are valid, and the filter matches a real message. Then check the consumer container log for mail-related errors:

```
docker compose logs -f webserver | grep -i mail
```

If you see authentication failures, the account password or app token is wrong. If you see connection timeouts, the container cannot reach the mail server. If the log shows the rule matched but no consume task started, the rule action or filter is misconfigured. A clean log with no mail lines means the scheduler is not triggering the rule at all.

## Check the watched volume

Confirm the import path inside the container matches the volume mount in your compose file. Run:

```
docker compose exec webserver ls -la /usr/src/paperless/consume
```

If the directory is missing or empty when a message should have been written, the mount is wrong or the consumer lacks write permission. Fix the volume mapping or permissions before retrying.

## Verification test

Send a single test email that matches the rule exactly. Watch the log for a consume task, then check the inbox for a new document. If the document appears, the **paperless ngx email import failed** condition is resolved. If it does not, note the last log line and compare it to the checks above.

## Rollback and recovery

If a change made things worse, revert the compose file and restart the stack. Your original documents remain in the data volume, so no import history is lost. For deeper diagnosis,

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

[Ask for help](/#consult).
