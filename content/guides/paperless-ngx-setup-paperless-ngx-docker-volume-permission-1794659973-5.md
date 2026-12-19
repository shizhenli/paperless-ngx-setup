---
title: "Paperless-ngx Upload Denied: Fix Docker Volume Ownership"
description: "Trace and repair Paperless-ngx Docker volume permission errors: check UID/GID ownership, bind mount modes, and verify uploads succeed."
seo_title: "Paperless-ngx Docker Volume Permission: Fix Denied Uploads"
seo_description: "Trace and repair Paperless-ngx Docker volume permission errors: check UID/GID ownership, bind mount modes, and verify uploads succeed."
keywords:
  - "paperless ngx docker volume permission"
date: "2026-11-16T10:04:06+08:00"
publishDate: "2026-11-16T10:04:06+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

Uploads fail with "Permission denied" and the consume folder stays empty, usually because the container user cannot write to the mounted volume. The **paperless ngx docker volume permission** problem is almost always an ownership mismatch between the host directory and the UID/GID the Paperless-ngx services run as, not a bug in the application itself.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Upload rejected in the web UI, no file in consume | Container user cannot write to the mount | `docker compose exec webserver id` and compare with `ls -ln` on the host path |
| Files land in consume but never process | Consumer cannot read or move the file | `docker compose logs consumer` for `PermissionError` |
| Works after `chmod 777`, breaks after reboot or restore | Ownership reset by backup tool or host umask | Check the directory owner with `stat` and review the backup restore process |
| Only some documents fail | Mixed ownership inside the volume from manual copies | `find` for files not owned by the service UID |
| Error mentions `media` or `data` path, not consume | Wrong mount target or read-only bind | Inspect the `volumes:` block in `docker-compose.yml` |

## Confirm which user the container actually runs as

Paperless-ngx images run as a non-root user by default. The UID is controlled by the `USERMAP_UID` and `USERMAP_GID` environment variables in your compose file. If those are unset, the image default applies, and it may not match the owner of your host directories.

Start by reading the effective identity inside the running container:

```bash
docker compose exec webserver id
docker compose exec consumer id
```

Both should report the same UID and GID. Next, compare that with the host directories. The default layout uses `./data` and `./media` bind mounts, but confirm your actual paths in `docker-compose.yml`:

```bash
ls -ln ./data ./media ./consume 2>/dev/null
stat -c '%u:%g %a %n' ./data ./media
```

The numeric owner from `ls -ln` must match the UID from `id`. If the container reports `1000` and the host directory is owned by `0` (root), writes will fail.

## Reproduce the failure in a controlled way

Before changing anything, capture the exact error. Drop a small test file into the consume directory from the host, then watch the consumer log:

```bash
echo test > ./consume/permission-check.txt
docker compose logs --tail=50 consumer
```

A permission failure appears as a `PermissionError` or an `OSError` referencing the consume path. If the file is processed normally, the problem is specific to the web upload path rather than the volume itself, which points to a different mount or a proxy issue.

You can also test write access directly from inside the container:

```bash
docker compose exec webserver sh -c 'touch /usr/src/paperless/consume/.write-test && rm /usr/src/paperless/consume/.write-test'
```

If that command fails, the volume permission is confirmed as the cause. If it succeeds but uploads still fail, check the webserver log for the actual exception rather than assuming ownership.

## Safe repair steps

Fix ownership rather than loosening permissions. Setting `chmod 777` masks the problem and creates a security gap; it also tends to be undone by the next restore.

1. Stop the stack so no process writes during the change: `docker compose down`.
2. Set ownership on the host directories to match the container UID/GID. Replace `1000:1000` with the values from `id`:

```bash
sudo chown -R 1000:1000 ./data ./media ./consume
```

3. Set directory permissions to `750` and file permissions to `640` as a reasonable baseline:

```bash
sudo find ./data ./media ./consume -type d -exec chmod 750 {} \;
sudo find ./data ./media ./consume -type f -exec chmod 640 {} \;
```

4. If you prefer to pin the identity explicitly, add the variables to the service definitions in `docker-compose.yml`:

```yaml
environment:
  USERMAP_UID: 1000
  USERMAP_GID: 1000
```

5. Start the stack again with `docker compose up -d`.

If the volume is a named Docker volume rather than a bind mount, ownership is set at creation. Remove and recreate it only after backing up, since deleting a named volume destroys the stored documents.

## Verification pass condition

Treat the repair as complete only when all of the following hold:

- `docker compose exec webserver sh -c 'touch /usr/src/paperless/consume/.write-test'` exits without error.
- A test upload from the web UI appears in the consume directory and is processed into a document.
- `docker compose logs consumer` shows no `PermissionError` for the test file.
- `ls -ln` on the host directories shows the expected UID/GID with no unexpected root-owned files.

If the test file processes but the original document still fails, the issue is likely the file itself or a duplicate check rather than permissions. See [Paperless-ngx duplicate documents on re-import](/guides/paperless-ngx-setup-paperless-ngx-duplicate-documents-1794645793-4/) for that path.

## Backup and rollback

Before changing ownership, record the current state so you can reverse it:

```bash
find ./data ./media ./consume -printf '%u:%g %m %p\n' > /tmp/paperless-perms-backup.txt
```

If the repair causes unexpected behavior, restore the recorded ownership and permissions from that file. For a full rollback, stop the stack, restore the directory from your regular backup, and reapply the original ownership. Keep the permissions backup alongside your document backup so a future restore does not reintroduce the mismatch.

## Related failure modes worth checking

Permission errors often appear alongside other consume-path problems. If the file is visible but never processed, review [Paperless-ngx consumer service restart](/guides/paperless-ngx-setup-paperless-ngx-consumer-service-restart-1794659961-2/) to rule out a stuck queue. If the path itself is wrong, [Paperless-ngx file path not found](/guides/paperless-ngx-setup-paperless-ngx-file-path-not-found-1794659969-4/) covers the watched volume configuration. For environments with multiple mounts, proxies, or external storage, the [diagnostic kit](/diagnostic-kit/) provides a structured check. If you need hands-on help, you can [book a consultation](/#consult).

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## FAQ

### Why does the upload fail only after a reboot?

A startup script, backup restore, or host umask is likely resetting ownership on the mounted directories. Check whether any cron job or restore process runs `chown` or extracts files as root, and confirm the container UID still matches the host owner after reboot.

### Can I just run the container as root to avoid this?

Running as root bypasses the ownership check but is not recommended. It creates root-owned files that later break non-root services and complicates backups. Fixing ownership to match the container UID is the durable solution.

### The container UID changed after an image update. What now?

Image updates can change the default UID if `USERMAP_UID` is not pinned. Set `USERMAP_UID` and `USERMAP_GID` explicitly in `docker-compose.yml`, then reapply ownership to match. Pinning the values prevents the mismatch from recurring.

### Files are readable but the consumer still reports permission errors

The consumer needs write access to move files out of consume and into the document store. Read permission alone is insufficient. Verify write access on both the consume directory and the media directory, and check that no parent directory blocks traversal with restrictive permissions.
