---
title: "Paperless-ngx Import Folder Not Detected: Fix the Watched Volume"
description: "Trace why Paperless-ngx ignores your watched import folder, confirm the container mount and permissions, and repair it with a safe rollback path."
seo_title: "Paperless-ngx Watch Folder Not Importing: Volume Detection Fix"
seo_description: "Trace why Paperless-ngx ignores your watched import folder, confirm the container mount and permissions, and repair it with a safe rollback path."
keywords:
  - "paperless ngx import folder not detected"
date: "2026-11-14T19:32:27+08:00"
publishDate: "2026-11-14T19:32:27+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

If Paperless-ngx shows no new documents after you drop files into the import folder, the container is almost never seeing that folder at all. The usual root cause is a mount mismatch: the host path in your Compose file, the container path in `PAPERLESS_CONSUME_DIR`, and the directory the consumer process actually watches are three different things, and only one of them is real. **paperless ngx import folder not detected** is a symptom of that disconnect, not a bug in the scanner.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Files sit in the host folder forever, no task appears | Host path not mounted into the container | `docker compose config` and `docker inspect` mounts |
| Consumer log shows `No such file or directory` for consume | `PAPERLESS_CONSUME_DIR` points at an unmounted path | Compare env var to the container mount target |
| Files vanish from the folder but no document appears | Consumer moved them, then OCR or task failed | Task log in the web UI and `docker compose logs consumer` |
| Permission denied in consumer log | UID/GID mismatch on the bind mount | `ls -ln` on host folder vs `PAPERLESS_UID`/`PAPERLESS_GID` |
| Works after restart, then stops again | Stale container or an inotify limit hit | `docker compose ps` and `fs.inotify.max_user_watches` |
| Only some file types ignored | Extension filter or unsupported format | `PAPERLESS_CONSUMER_SUBDIRS_AS_TAGS` and supported types |

## Confirm what the container actually sees

Start by reading the running configuration rather than the file you think you edited. Compose merges overrides, and a stale container keeps the old mount until it is recreated.

```bash
# Show the resolved Compose configuration, including merged overrides
docker compose config

# List the mounts on the running service
docker inspect paperless-ngx \
  --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} ({{.Type}}){{println}}{{end}}'

# Show the consume-related environment variables inside the container
docker compose exec webserver env | grep -i consume
```

Compare three values: the host directory you copy files into, the `Source` from `docker inspect`, and the `Destination` that `PAPERLESS_CONSUME_DIR` resolves to. If the host path is not listed as a `Source`, nothing you place there will ever be imported. If the destination differs from the env var, the consumer watches an empty directory inside the container.

Then look at the consumer log. This is the fastest way to separate a mount problem from a processing problem:

```bash
docker compose logs --tail=200 consumer
```

A mount problem produces repeated `FileNotFoundError`, `No such file or directory`, or a consumer that starts and immediately idles with no watch registered. A processing problem produces a task entry that starts and then errors, which you should read alongside [the consume path and task log walkthrough](/guides/paperless-ngx-setup/).

## Reproduce the failure on purpose

Before changing anything, prove the failure is deterministic. Create a small test file on the host and watch for it inside the container:

```bash
# Host side
echo 'test' > /srv/paperless/consume/probe.txt

# Container side: does the file exist where the consumer looks?
docker compose exec webserver ls -ln "${PAPERLESS_CONSUME_DIR:-/usr/src/paperless/consume}"
```

If the file is absent inside the container, the mount is wrong and no amount of restarting the consumer will help. If the file is present but owned by a UID the consumer cannot read, you have a permission fault, covered in [the Docker volume permission fix](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/). If the file is present, readable, and still not consumed, the consumer process itself is the suspect.

One more check worth running: confirm the consumer is actually running and not crash-looping.

```bash
docker compose ps
docker compose logs --tail=50 consumer | grep -iE 'error|traceback|watch'
```

## Repair the mount safely

Back up first. Copy the Compose file and the database before you touch anything:

```bash
cp docker-compose.yml docker-compose.yml.bak.$(date +%F)
docker compose exec -T db pg_dump -U paperless paperless > paperless-backup-$(date +%F).sql
```

Then correct the mismatch. The reliable pattern is a single bind mount whose host path and container path are explicit, with the env var pointing at the container path:

```yaml
services:
  webserver:
    volumes:
      - /srv/paperless/consume:/usr/src/paperless/consume
    environment:
      PAPERLESS_CONSUME_DIR: /usr/src/paperless/consume
```

Recreate the container so the new mount takes effect, then verify:

```bash
docker compose up -d --force-recreate webserver
docker compose exec webserver ls -ln /usr/src/paperless/consume
```

If the consumer runs as a separate service in your stack, recreate that service too. A restart alone does not pick up mount changes; only recreation does.

**Verification pass condition:** drop a single known-good PDF into the host folder, wait up to the polling interval (default is short, but allow a minute), and confirm three things — the file disappears from the consume folder, a task appears in the web UI under Tasks, and the document shows up in the Documents list with a text layer. If the file disappears but no document appears, the mount is fixed and you now have a processing fault, which is a different investigation.

**Rollback:** if the recreated container fails to start or the web UI stops responding, restore the saved Compose file, run `docker compose up -d --force-recreate`, and confirm the original state returns. The database dump is your fallback if a migration ran unexpectedly; restore it only if the schema changed.

## When the mount is correct but imports still stall

A correct mount with a silent consumer usually means the queue is blocked by an earlier task. Check the Tasks page for anything in a running state for longer than expected, and read [the consumer service restart procedure](/guides/paperless-ngx-setup-paperless-ngx-consumer-service-restart-1794659961-2/) before restarting anything. Restarting a consumer mid-task can leave partial files in the consume directory, which then get re-imported and trigger duplicate warnings — see [the deduplication check fix](/guides/paperless-ngx-setup-paperless-ngx-duplicate-documents-1794645793-4/) if that happens.

For stacks with multiple containers, network shares, or NAS-backed volumes, the failure surface is larger than a single bind mount. The [diagnostic kit](/diagnostic-kit/) collects the mount table, env vars, and consumer logs in one pass so you are not guessing across three terminals. If you would rather have the configuration reviewed directly, you can [book a short session](/#consult) and bring the output with you.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## FAQ

### Why does Paperless-ngx ignore files in my import folder after a reboot?

Most often the bind mount is defined with a relative host path, so it resolves differently depending on where Compose is invoked. Use an absolute host path in the volume definition and recreate the container. A second common cause is a NAS or network share that mounts after Docker starts, leaving the container with an empty directory until it is recreated.

### Do I need to restart the consumer or the whole stack after changing the folder?

Recreate the service that holds the mount. `docker compose restart` keeps the existing container and its mount table, so it will not pick up a changed volume. Use `docker compose up -d --force-recreate <service>` and then confirm with `docker inspect` that the new source path is present.

### The file disappears from the folder but no document is created. What now?

The consumer picked the file up, so the mount is working. Open the Tasks page in the web UI and read the failed task's detail, then check `docker compose logs --tail=200 consumer` for the matching traceback. OCR failures, unsupported file types, and permission errors on the document store all present this way.

### Can I use subfolders inside the consume directory?

Yes, the consumer walks subdirectories, and `PAPERLESS_CONSUMER_RECURSIVE` controls whether it descends into them. If subfolders are being skipped, confirm that variable is set to `true` and that the subdirectory is readable by the consumer's UID. Subfolder names can also be mapped to tags, which is worth checking if documents import without the tags you expected.
