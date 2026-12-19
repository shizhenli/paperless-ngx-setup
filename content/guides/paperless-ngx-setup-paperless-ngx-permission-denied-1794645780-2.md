---
title: "Paperless-ngx Permission Denied on Docker Import Volume: Fix It"
description: "Diagnose and repair Paperless-ngx permission denied errors on a Docker import volume, with safe ownership fixes, verification, and rollback steps."
seo_title: "Paperless-ngx Permission Denied on Docker Import Volume: Fix"
seo_description: "Diagnose and repair Paperless-ngx permission denied errors on a Docker import volume, with safe ownership fixes, verification, and rollback steps."
keywords:
  - "paperless ngx permission denied"
date: "2026-11-14T19:32:27+08:00"
publishDate: "2026-11-14T19:32:27+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Document Workflow"
category_slug: "document-workflow"
---

A **paperless ngx permission denied** error on the Docker import volume almost always means the container process cannot read the file you dropped into the watched folder, or cannot write to the consume directory it moves files into. The message appears in the consumer log or the web UI task list, and the document never reaches the archive. The usual root cause is a UID/GID mismatch between the host user who owns the mounted folder and the user Paperless-ngx runs as inside the container.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `PermissionError: [Errno 13] Permission denied` in consumer log | Container UID cannot read the source file | `ls -ln` on the file and the mount point |
| Upload fails in the web UI but CLI import works | Web process writes to a different path than the consumer | Compare `PAPERLESS_CONSUMPTION_DIR` with the mounted volume |
| File sits in the import folder and never moves | Directory is readable but not writable by the consumer user | `stat -c '%U %G %a'` on the consume directory |
| Error mentions `media/documents` or `originals` | Document store ownership is wrong, not the import folder | Check ownership of the `media` volume |
| Works after `chmod 777` then breaks after restart | Ownership was patched, not the container user mapping | Inspect `PAPERLESS_UID` and `PAPERLESS_GID` in compose |
| Permission denied only for files copied from a network share | Share preserves foreign UID/GID or ACLs | `getfacl` on the source file |

## Reproduce the failure and read the real error

The consumer log is the fastest source of truth. Run the container stack, drop a test PDF into the import folder, and watch the log:

```bash
# From the directory holding docker-compose.yml
docker compose logs -f webserver consumer | grep -i -E 'permission|errno|denied'

# Confirm what the container sees and who it runs as
docker compose exec webserver id
docker compose exec webserver ls -ln /usr/src/paperless/consume

# Compare with the host side
ls -ln /srv/paperless/consume
stat -c '%U %G %a %n' /srv/paperless/consume
```

If the container reports `uid=1000(paperless) gid=1000(paperless)` but the host folder is owned by `root:root` with mode `755`, the consumer can list the directory but cannot move or delete files inside it. That produces the classic `PermissionError: [Errno 13] Permission denied` when the consumer tries to rename the file into the consume staging area.

Also check the compose file for the volume mapping and the user settings:

```yaml
services:
  webserver:
    user: "1000:1000"
    environment:
      PAPERLESS_UID: 1000
      PAPERLESS_GID: 1000
    volumes:
      - /srv/paperless/consume:/usr/src/paperless/consume
      - /srv/paperless/media:/usr/src/paperless/media
```

If `user:` is set but the host directories are owned by a different UID, you have found the mismatch. If `user:` is absent, the container runs as the image default, which may not match your host user either.

## Confirm the mount is the one you think it is

A frequent trap is editing the wrong folder. The host path in `docker-compose.yml` must match the path where you actually drop files. Verify with:

```bash
docker compose exec webserver df -h /usr/src/paperless/consume
docker compose exec webserver findmnt /usr/src/paperless/consume
```

If the mount source is not the directory you are copying into, fix the compose mapping first. Permission changes on the wrong directory will not help. For a deeper walkthrough of volume mapping and ownership, see [Paperless-ngx Docker Volume Permission: Fix Denied Upload and Import Access](/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/).

## Safe repair steps

Back up before changing ownership. Ownership changes are reversible, but a bad recursive `chown` on the wrong path is not.

1. Stop the stack: `docker compose down`.
2. Record current ownership: `find /srv/paperless -maxdepth 2 -printf '%u:%g %m %p\n' > /tmp/paperless-ownership-before.txt`.
3. Set ownership to match the container user. If the container runs as UID/GID 1000:

```bash
sudo chown -R 1000:1000 /srv/paperless/consume /srv/paperless/media
sudo chmod -R u+rwX,g+rwX /srv/paperless/consume /srv/paperless/media
```

4. If you use a network share, apply ACLs instead of relying on numeric ownership:

```bash
sudo setfacl -R -m u:1000:rwX /srv/paperless/consume
sudo setfacl -R -d -m u:1000:rwX /srv/paperless/consume
```

5. Start the stack: `docker compose up -d`.

Avoid `chmod 777` as a permanent fix. It masks the mismatch and leaves the document store world-writable.

## Verification pass condition

The repair is complete only when all of these are true:

- `docker compose exec webserver id` shows the UID/GID you set ownership to.
- `docker compose exec webserver touch /usr/src/paperless/consume/.write-test` succeeds and the file appears on the host.
- A test PDF dropped into the import folder moves out of the folder within the consumer poll interval.
- `docker compose logs consumer` shows no `PermissionError` or `Errno 13` for that file.
- The document appears in the web UI with a searchable text layer.

If the file moves but OCR text is empty, the problem has shifted to the text layer; see [Paperless-ngx OCR Produces an Empty Document: Diagnose the Text Layer](/guides/paperless-ngx-setup-paperless-ngx-ocr-empty-text-1794645797-5/). If the file never moves at all, check whether the consumer is running: [Paperless-ngx Consumer Service Restart: Clear a Stuck Consume Queue Safely](/guides/paperless-ngx-setup-paperless-ngx-consumer-service-restart-1794659961-2/).

## Rollback procedure

If the repair makes things worse, restore the recorded ownership:

```bash
docker compose down
# Reapply ownership from the saved snapshot line by line, or use:
while read -r owner mode path; do
  sudo chown "$owner" "$path"
  sudo chmod "$mode" "$path"
done < /tmp/paperless-ownership-before.txt
docker compose up -d
```

Keep the snapshot file until you have confirmed a successful import. If you changed compose settings, revert the `user:` and `PAPERLESS_UID`/`PAPERLESS_GID` lines to their previous values before restarting.

![A scanned document and Paperless-ngx search result on a laptop](/images/service-detail-960.webp "Paperless-ngx OCR and search verification")

## FAQ

### Why does Paperless-ngx say permission denied when the file is owned by my user?

Because the container does not run as your host user. The consumer process runs as the UID/GID defined by the image or by `PAPERLESS_UID`/`PAPERLESS_GID`. If those numbers differ from the host file owner, the kernel denies access even though the file looks fine in your file manager. Compare `docker compose exec webserver id` with `ls -ln` on the file.

### Can I fix paperless ngx upload permission denied by changing only the consume folder?

Sometimes, but not always. Uploads through the web UI write to the media and document store paths as well as the consume directory. If only the consume folder is fixed, uploads may still fail when the web process tries to write the original or archive copy. Check ownership on both the consume and media volumes.

### Why does the permission error return after a container restart?

If you fixed ownership with a one-off `chown` but the compose file still sets a different `user:` or `PAPERLESS_UID`, a restart can recreate files or directories with the container's configured UID. Align the compose settings with the host ownership so the fix survives restarts.

### Is it safe to run chmod 777 on the import folder?

No. It makes the folder world-writable, which is a security risk and hides the real UID mismatch. Use ownership or ACLs that grant only the container user the access it needs. If you already used 777, revert to `755` or `750` and apply the correct ownership.

## When the mismatch is not the whole story

If ownership is correct and the error persists, the problem may involve SELinux labels, rootless Docker, or a bind mount that is not actually mounted. These cases need a closer look at the host security context and the container runtime. For complex environments, the [diagnostic kit](/diagnostic-kit/) provides a structured check of mounts, UIDs, and logs. If you want a second pair of eyes on a production setup, you can [book a consultation](/#consult) without any obligation.
