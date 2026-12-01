---
title: Mount
description: "Mount a Podstack Storage bucket with rclone on a GPU machine or in a container, remount it on restart, and attach a bucket at launch."
weight: 40
keywords:
  - rclone mount
  - FUSE
  - systemd
  - storage bucket
---

# Mount

A bucket is not a disk. Mount it with rclone when a process should see files. Copy it with `rclone copy` or `rclone sync` when FUSE is not available. Uploading and downloading without a mount is on [Upload and download](/docs/storage/upload-download/).

## rclone

Install rclone on the machine, then configure the remote. `access_key_id` is the storage access key prefixed `PS`. `region` is the bucket's region.

```ini
[podstack]
type = s3
provider = Other
endpoint = https://storage.podstack.ai
access_key_id = PS...
secret_access_key = ...
region = ap-southeast-1
force_path_style = true
```

```sh
sudo mkdir -p /mnt/podstack
rclone mount podstack:datasets /mnt/podstack \
  --vfs-cache-mode full \
  --vfs-cache-max-size 20G \
  --dir-cache-time 72h \
  --vfs-read-chunk-size 64M \
  --vfs-read-chunk-size-limit 1G \
  --buffer-size 64M \
  --daemon
```

`--vfs-cache-mode full` caches reads and writes on local disk. Object storage does not support random writes without that cache. The cache size is a local-disk limit; lower it when the instance disk is small. `--daemon` returns as soon as the mount is up. Stop it with `fusermount -u /mnt/podstack`.

The bucket page on [Storage](https://podstack.ai/app/storage) prints a shorter mount line for the same endpoint and region. Add the cache flags above when a training job will read or write through the mount.

## Remount after restart

The instance disk keeps `/mnt/podstack` only while that instance exists. This unit mounts the bucket again when the machine boots.

`/etc/systemd/system/podstack-storage.service`:

```ini
[Unit]
Description=Mount Podstack Storage
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
ExecStart=/usr/bin/rclone mount podstack:datasets /mnt/podstack \
  --config /root/.config/rclone/rclone.conf \
  --vfs-cache-mode full \
  --vfs-cache-max-size 20G \
  --dir-cache-time 72h \
  --vfs-read-chunk-size 64M \
  --vfs-read-chunk-size-limit 1G \
  --buffer-size 64M \
  --allow-other
ExecStop=/bin/fusermount -u /mnt/podstack
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

`--allow-other` needs `user_allow_other` in `/etc/fuse.conf`.

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now podstack-storage.service
```

Put the rclone config at the `--config` path. The access key in that file is the `PS` key, not the `ps_live_` API key.

## Containers

The container needs FUSE:

```sh
docker run --rm -it \
  --device /dev/fuse \
  --cap-add SYS_ADMIN \
  your-image
```

Install rclone in the image, use the same config and `rclone mount` flags, and keep the process in the foreground (omit `--daemon`) when it is the container's main process. Without `/dev/fuse`, the mount fails. Use the copy below instead.

## When FUSE is not available

`rclone copy` and `rclone sync` use HTTPS only. They leave a normal directory, not a live mount. Run the copy again when you want newer objects.

```sh
rclone copy podstack:datasets /data/datasets --progress
rclone sync /data/datasets podstack:datasets --progress
```

`sync` makes the destination match the source, including deletions. `copy` adds and updates files and leaves extra destination files in place.

## Attach a bucket at launch

The launch wizard does not run `rclone mount`. It can pass the bucket to the new machine.

On the GPU launch screen, the price summary has a **Storage** dropdown. **No bucket** is the default. Pick a bucket and launch. The [Jobs](https://podstack.ai/app/jobs) form has **Storage bucket (optional)**; enter the bucket name, such as `datasets`.

The instance or job then has these environment variables:

| Variable | Value |
| --- | --- |
| `PODSTACK_STORAGE_BUCKET` | Bucket name |
| `PODSTACK_STORAGE_REGION` | Bucket region id |
| `PODSTACK_STORAGE_ENDPOINT` | `https://storage.podstack.ai` |
| `AWS_DEFAULT_REGION` | Bucket region id |
| `AWS_S3_ENDPOINT` | `https://storage.podstack.ai` |
| `AWS_ACCESS_KEY_ID` | Newest `PS` key that is not revoked |
| `AWS_SECRET_ACCESS_KEY` | That key's secret |

The access key variables are set only when the project already has a storage key. Create one in the [quickstart](/docs/storage/quickstart/) before you launch. The CLI and the Python SDK do not send `storage_bucket`; use the console for that field.

A startup script on the machine can mount with the injected values:

```sh
#!/bin/sh
set -eu
mount_point="/mnt/podstack"
mkdir -p "$mount_point"
rclone mount ":s3:${PODSTACK_STORAGE_BUCKET}" "$mount_point" \
  --s3-provider Other \
  --s3-endpoint "${PODSTACK_STORAGE_ENDPOINT}" \
  --s3-region "${PODSTACK_STORAGE_REGION}" \
  --s3-env-auth \
  --s3-force-path-style \
  --vfs-cache-mode full \
  --vfs-cache-max-size 20G \
  --dir-cache-time 72h \
  --vfs-read-chunk-size 64M \
  --vfs-read-chunk-size-limit 1G \
  --buffer-size 64M
```

`--s3-env-auth` reads `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. This script stays in the foreground so a process manager can restart it.

## Data that should survive the machine

Write checkpoints, datasets, and anything you still need after the machine stops into the bucket. The instance disk is deleted when you terminate the instance, when an off schedule stops it, or when a deletion rule deletes it. The bucket is not. On the next machine, pick the same bucket at launch or mount it again, then read the objects back.

Deleting or replacing an object can still be billed for the rest of the 30-day minimum. See [Pricing](/docs/storage/pricing/).
