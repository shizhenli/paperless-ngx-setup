---
title: "Paperless-ngx File Path Not Found: Repair the Watched Import Volume"
description: "Trace a Paperless-ngx file path not found error to the consume volume, mount, or permissions, then repair it and verify imports resume."
seo_title: "Paperless-ngx File Path Not Found: Watched Volume Repair Steps"
seo_description: "Trace a Paperless-ngx file path not found error to the consume volume, mount, or permissions, then repair it and verify imports resume."
keywords:
  - "paperless ngx file path not found"
date: "2026-11-16T09:04:06+08:00"
publishDate: "2026-11-16T09:04:06+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

A **paperless ngx file path not found** error almost always means the consumer cannot resolve the consume directory it was told to watch: the path inside the container does not exist, the host bind mount is missing or misspelled, or the directory is present but unreadable. The application is not losing your documents; it is failing to open a directory that the configuration promises is there.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `FileNotFoundError` or `No such file or directory` in the consumer log | Consume path inside the container does not exist | `docker compose exec webserver ls -ld /usr/src/paperless/consume` |
| Import folder empty in the UI, files sit untouched on the host | Host bind mount missing, wrong source path, or relative path resolved elsewhere | `docker compose config` and compare `volumes:` entries |
| Error appears only after a `docker compose up -d` or host reboot | Volume declared but not mounted, or NAS/share not yet available at boot | `docker compose ps` and `docker inspect` mount list |
| `Permission denied` alongside the not-found message | Directory exists but the container user cannot traverse it | Ownership and mode of the host directory |
| Web UI loads, uploads work, only the watched folder fails | `PAPERLESS_CONSUME_DIR` or `PAPERLESS_CONSUMPTION_DIR` points at a stale path | Environment variables in `.env` and `docker-compose.yml` |
| Error after moving data to a new disk | Old absolute path still referenced in compose or `.env` | Search config for the previous mount root |

## Reproduce the failure before changing anything

Confirm the path from the container's point of view, not the host's. The host path is irrelevant to Paperless-ngx; only what the container sees matters.

```bash
# 1. Show the resolved compose configuration, including volume mappings
docker compose config | grep -A4 -i consume

# 2. List the consume directory as the container sees it
docker compose exec webserver ls -ld /usr/src/paperless/consume

# 3. Check the consumer's recent log lines for the exact path in the error
docker compose logs --tail=200 consumer | grep -i -E "no such file|not found|consume"

# 4. Inspect the actual mount source and destination
docker inspect $(docker compose ps -q webserver) \
  --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} ({{.Type}}){{println}}{{end}}'
```

Compare the destination in step 4 with the path in the error message from step 3. If they differ, the configuration and the running container disagree, which usually means the stack was not recreated after an edit. If they match but step 2 fails, the host source directory is missing or the mount is empty.

On a bare-metal install rather than Docker, the equivalent check is `ls -ld` against the `CONSUMPTION_DIR` value in `/opt/paperless/paperless.conf` or the systemd environment file, plus `journalctl -u paperless-consumer -n 100` for the failing path.

## Repair the path without losing queued documents

Work in this order. Each step is reversible, and none of them deletes document data.

1. **Back up first.** Copy `docker-compose.yml`, `.env`, and the data directory (`docker compose exec -T webserver tar czf - /usr/src/paperless/data /usr/src/paperless/media > paperless-backup-$(date +%F).tar.gz`). Keep the archive off the host you are editing.
2. **Stop the consumer only.** `docker compose stop consumer` halts intake while leaving the web UI and database running, so you can inspect state without new files arriving.
3. **Confirm the host directory exists.** Create it if it does not: `mkdir -p /srv/paperless/consume`. An empty directory is fine; a missing one is the fault.
4. **Align the bind mount.** In `docker-compose.yml`, the mapping must read `- /srv/paperless/consume:/usr/src/paperless/consume`. Use absolute paths on the host side. Relative paths resolve against the compose file location and are a frequent source of silent mismatches.
5. **Align the environment variable.** If you set `PAPERLESS_CONSUME_DIR` or `PAPERLESS_CONSUMPTION_DIR`, its value must be the container path (`/usr/src/paperless/consume`), not the host path. Remove the variable entirely if you rely on the default.
6. **Recreate, do not just restart.** `docker compose up -d --force-recreate webserver consumer` applies new volume definitions. A plain `restart` keeps the old mount table.
7. **Re-check permissions.** The container runs as a non-root user by default. If the host directory is owned by root with mode `700`, the container cannot traverse it and the error can surface as not-found rather than denied. Set ownership to match `PAPERLESS_UID` and `PAPERLESS_GID`, typically `chown -R 1000:1000 /srv/paperless/consume`.

If the directory is on a network share, confirm the share is mounted on the host before the container starts. A container started against an unmounted mountpoint sees an empty local directory, and files written there disappear when the share mounts later.

## Verification pass condition

Drop one small PDF into the host consume directory and watch the consumer log. The repair is complete when all of the following hold:

- `docker compose exec webserver ls -ld /usr/src/paperless/consume` returns a directory listing with no error.
- The consumer log shows the file being picked up and processed, with no `No such file or directory` lines after the timestamp of your restart.
- The document appears in the web UI with a task status of success, and the file is removed from the consume directory.
- `docker compose logs --since 10m consumer | grep -ci "not found"` returns `0`.

If the file is picked up but never indexed, the path problem is solved and you are looking at a different fault; see [Paperless-ngx PDF Not Indexed: Fix an Empty OCR Text Layer](/guides/paperless-ngx-setup-paperless-ngx-pdf-not-indexed-1794659965-3/).

## Rollback if the repair makes things worse

Restore the configuration files from your backup, then run `docker compose up -d --force-recreate`. If you also restored the data archive, stop the stack first (`docker compose down`), extract the archive over the data and media paths, then bring it back up. Verify with the same pass condition above. Documents already consumed are unaffected by consume-path changes, so a rollback costs you intake time, not stored records.

## FAQ

### Why does the error say not found when the folder clearly exists on the host?

The container does not see the host filesystem. It sees only what the bind mount exposes at the container path. If the mount source is wrong, the destination directory inside the container is absent or empty, and the consumer reports not found even though the host folder is full of files.

### Can I point the consume directory at a subfolder of my documents store?

You can, but it is a poor arrangement. The consume directory is transient and files are removed after processing, while the media directory is the permanent store. Keeping them separate avoids accidental deletion and makes backups predictable.

### The path is correct but files are ignored. What else should I check?

Check that the consumer service is actually running and that the directory is not excluded by `PAPERLESS_CONSUMER_IGNORE_PATTERNS`. Also confirm the file extension is one Paperless-ngx accepts. A running consumer with a valid path but no activity usually points at the queue rather than the mount; see [Paperless-ngx Document Stuck in Consume: Diagnose the Queue Before It Clears](/guides/paperless-ngx-setup-paperless-ngx-document-stuck-in-consum-1794645801-6/).

### Do I need to restart the whole stack after fixing the mount?

No. Recreating the `webserver` and `consumer` services is enough. Restarting the database or broker adds risk without changing the mount table.

## Related checks

If the path resolves but the consumer still refuses to start, the next likely layer is file ownership; [Paperless-ngx Docker Volume Permission: Fix Denied Upload and Import Access](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/) covers that case. For a full read of the consume path and task log, use [Paperless-ngx Import or OCR Fails: Read the Consume Path and Task Log](/guides/paperless-ngx-setup/).

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

If the stack spans multiple hosts, network storage, or a reverse proxy and the path error keeps returning, the [diagnostic kit](/diagnostic-kit/) collects the mount, permission, and log evidence in one pass. For hands-on help with a stubborn deployment, you can [book a consultation](/#consult).
