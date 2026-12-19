---
title: "Paperless-ngx Email Import Failed: Fix the Mail Rule and IMAP Fetch"
description: "Trace a failed Paperless-ngx email import from mail rule settings through IMAP fetch and task logs, then repair it and verify a document lands."
seo_title: "Paperless-ngx Email Import Failed: Repair the Mail Rule and IMAP"
seo_description: "Trace a failed Paperless-ngx email import from mail rule settings through IMAP fetch and task logs, then repair it and verify a document lands."
keywords:
  - "paperless ngx email import failed"
date: "2026-11-14T19:32:27+08:00"
publishDate: "2026-11-14T19:32:27+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

When **paperless ngx email import failed** appears in the task log, the mail rule usually cannot authenticate or cannot see the configured IMAP folder, so the fetch task errors before any document is created. The most common root cause is a rule that points at the wrong folder or uses credentials the mail account rejects. This guide walks the same path the worker takes, so you can confirm where the import stops.

## Quick triage: match the signal to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Task log shows `AUTHENTICATIONFAILED` or `LOGIN failed` | Wrong password, app password required, or IMAP disabled on the mailbox | Test the same credentials with `openssl s_client` or a mail client |
| Task log shows `NO such folder` or `Mailbox does not exist` | Mail rule folder name does not match the server's folder path | List folders with `curl` IMAP or the mail client's folder tree |
| Task completes but no document appears | Message matched the rule but was skipped as already processed or filtered | Check the rule's filter and the processed-mail marker |
| Task log shows connection timeout or `Connection refused` | Wrong host, port, or TLS mode; container cannot reach the mail server | Test TCP reachability from inside the container |
| Import works for one rule, fails for another | Rule-level filter, owner, or folder mismatch | Compare the failing rule against the working one field by field |

## How the email import path actually runs

Paperless-ngx does not poll mail from the web UI. A scheduled task, usually `paperless-ngx` celery beat, enqueues a mail fetch job. The worker connects over IMAP, lists the configured folder, applies the mail rule filters, downloads matching messages, and hands each attachment to the consume pipeline. A failure at any of those stages shows up in the task log, not in the browser.

That means the first diagnostic step is always the task log. Open the Paperless-ngx web UI, go to **Tasks**, and filter for the mail-related task. The task name usually contains `mail` or the rule name. Expand the failed task and read the traceback. The exception type tells you which stage broke: authentication, folder listing, message fetch, or attachment consumption.

If the task list is empty, the scheduler is not running. Check that the `celerybeat` service is up in your compose stack:

```bash
docker compose ps
docker compose logs --tail=100 celerybeat
```

A stopped beat service means no mail fetch is ever queued, which looks like a silent failure in the UI.

## Reproduce the failure outside Paperless-ngx

Before changing any rule, confirm the mailbox itself works. Run an IMAP login from the host or from inside the container, depending on where Paperless-ngx runs.

```bash
# Test IMAP login and list folders
openssl s_client -connect imap.example.com:993 -crlf -quiet <<'EOF'
a1 LOGIN "user@example.com" "app-password-here"
a2 LIST "" "*"
a3 LOGOUT
EOF
```

If the login fails here, the problem is the account, not Paperless-ngx. Common causes are a normal password where an app password is required, IMAP disabled in the mail provider settings, or a firewall blocking port 993. If the login succeeds but `LIST` does not show the folder named in your mail rule, the rule's folder path is wrong. IMAP folder names are case-sensitive on many servers and often include a prefix such as `INBOX.` or `[Gmail]/`.

If the host test works but the container fails, the container's network or DNS is the issue. Run the same test inside the container:

```bash
docker compose exec webserver sh -c "getent hosts imap.example.com"
docker compose exec webserver sh -c "nc -vz imap.example.com 993"
```

A DNS failure or refused connection inside the container points to compose networking, not the mail rule.

## Check the mail rule fields against the server

Open **Settings > Mail** in Paperless-ngx and inspect the failing rule. Four fields cause most failures:

- **IMAP server and port**: must match the server's TLS port, usually 993. Port 143 without STARTTLS often fails.
- **Username and password**: use the full email address if the provider requires it, and an app password if two-factor authentication is on.
- **Folder**: must match the exact folder name returned by `LIST`, including prefixes.
- **Filter**: a filter that matches nothing produces a successful task with no document. Check the filter against a real message in that folder.

Also confirm the rule is enabled and that the account has not been marked as processed. Paperless-ngx tracks processed messages so it does not import the same email twice. If you are testing with an old message, the rule may skip it because it was already seen. Send a fresh test message with a unique subject and a small PDF attachment.

## Repair steps and verification

Make one change at a time and re-run the mail task from **Tasks** or wait for the next scheduled run. After each change, check the task log for a new result.

1. Fix credentials or folder path in **Settings > Mail** and save.
2. Trigger the mail fetch task manually from the task list if the UI offers a run action, or wait for the schedule.
3. Watch the task log for a completed status and a document count.
4. Confirm the document appears in **Documents** with the expected correspondent and tags.

The verification pass condition is specific: the mail task completes without an exception, the log reports at least one message processed, and a new document appears in the document list with the attachment's content. If the task completes but no document appears, the message was filtered or already processed, not imported.

If the attachment is fetched but the document is empty or unsearchable, the problem has moved downstream into OCR. See [Paperless-ngx OCR Produces an Empty Document: Diagnose the Text Layer](/guides/paperless-ngx-setup-paperless-ngx-ocr-empty-text-1794645797-5/) for that path.

## Backup and rollback before you change rules

Export the current mail rule configuration before editing. In the web UI, note the rule fields, or back up the database if you are changing several rules:

```bash
docker compose exec -T db pg_dump -U paperless paperless > paperless-backup-$(date +%F).sql
```

If a change makes things worse, restore the rule fields from your notes or restore the database dump. Keep the backup until the mail task has completed successfully at least twice on the normal schedule.

## Related failure paths

Email import shares the consume pipeline with other import sources, so a mail failure can mask a deeper problem. If the task fetches the message but the document never lands, check [Paperless-ngx Document Stuck in Consume: Diagnose the Queue Before It Clears](/guides/paperless-ngx-setup-paperless-ngx-document-stuck-in-consum-1794645801-6/). If the attachment is saved but the file path is wrong, see [Paperless-ngx File Path Not Found: Fix the Watched Import Volume](/guides/paperless-ngx-setup-paperless-ngx-file-path-not-found-1794659969-4/).

For environments with multiple mail rules, proxies, or container networking changes, the [diagnostic kit](/diagnostic-kit/) provides a structured check sequence. If you need help interpreting a task traceback, you can [request a consultation](/#consult).

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## FAQ

### Why does the mail task succeed but no document is imported?

The task succeeded because the IMAP connection and folder listing worked. No document means the rule filter matched nothing, the message was already marked as processed, or the attachment type is excluded. Send a fresh message with a simple PDF and check the rule filter against its subject and sender.

### Which log shows the real email import error?

The task log in the Paperless-ngx web UI under **Tasks** shows the traceback for the mail fetch job. Container logs for the worker and beat services show scheduling and connection errors. Start with the task log, then check `docker compose logs worker` if the task never appears.

### Can I use a normal password instead of an app password?

Only if the mail provider allows it. Providers with two-factor authentication usually reject normal passwords over IMAP and require an app-specific password. If the login test fails with `AUTHENTICATIONFAILED`, generate an app password and update the mail rule.

### Why does email import work for one rule and fail for another?

Each rule has its own folder, filter, and owner settings. Compare the failing rule against the working one field by field, especially the folder path and filter. A rule pointing at a folder that does not exist on the server will fail even when another rule on the same account works.
