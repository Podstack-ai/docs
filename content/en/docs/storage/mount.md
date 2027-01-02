---
title: Mount
description: "Attach a Global Drive bucket when you launch a VM, or mount another bucket on a VM with the CLI. Containers and jobs cannot mount buckets."
weight: 40
keywords:
  - storage mount
  - /workspace/storage
  - podstack storage mount
  - podstack storage pull
---

# Mount

A bucket can show up as a folder on a VM instance. Files you put in that folder stay in the bucket after the machine stops. Uploading and downloading without a folder is on [Upload and download](/docs/storage/upload-download/).

Mounting needs a VM. A container environment (the base image or a framework image) and a job cannot mount a bucket. From those, use `podstack storage push` and `pull`, or any S3 client.

These commands are in CLI 1.4.0.

## Attach a bucket at launch

On the GPU launch screen, choose the **VM** environment. The **Access** step then has a **Storage** dropdown. **No bucket** is the default. Pick a bucket and launch.

With a container environment the dropdown is not shown, and the API refuses `storage_bucket` for a container or a job with `400`.

The bucket appears at `/workspace/storage`. The instance page shows that path and one of these statuses:

| Status | Meaning |
| --- | --- |
| Connecting | The folder is still being attached. |
| Ready | `/workspace/storage` has the bucket. |
| Couldn't connect | The folder is not attached. Click **Retry**. |

The CLI is already installed and signed in on a Podstack machine.

## Mount another bucket

`podstack storage ls` lists the buckets in this project. Attach one with:

```sh
podstack storage mount datasets
podstack storage mount datasets ~/podstack/datasets
```

The first argument is the bucket name. The second is the folder. Leave the folder off and the command uses `/workspace/storage` when that location can be written, and `~/podstack/<bucket>` otherwise. Pass a path when `/workspace/storage` already has the bucket from launch. The folder has to be empty.

The command prints `Mounted datasets at ~/podstack/datasets`. Running it again on a folder that is already attached is safe.

```sh
podstack storage mounts
podstack storage unmount ~/podstack/datasets
```

`mounts` lists each attached folder and its bucket. With none, it prints `No attached folders.` `unmount` takes the folder path and prints `Unmounted ~/podstack/datasets`.

`--persist` attaches the folder again after a reboot:

```sh
podstack storage mount datasets ~/podstack/datasets --persist
```

On a Podstack machine the CLI is already there. On another machine, [install the CLI](/docs/cli/install/) and sign in:

```sh
podstack auth login
```

When there is no terminal to answer a question, pass `--yes`.

## Copy files

`pull` downloads an object. `push` uploads one. `--recursive` copies a directory.

```sh
podstack storage pull datasets/weights/model.bin ./model.bin
podstack storage pull datasets/weights/ ./checkpoints --recursive

podstack storage push datasets weights/model.bin ./model.bin
podstack storage push datasets weights ./data --recursive
```

`pull` without a destination saves the file in the current directory, using the object name. A prefix needs `--recursive`. `push` quotes the prepaid charge, then uploads. Every upload is billed for the 30-day minimum, including replacements. `get` is another name for `pull`.

## After the machine stops

The instance disk is deleted when you terminate the instance, when an off schedule stops it, when a deletion rule deletes it, when the instance is terminated for a low wallet balance, or when the host reclaims the machine. That disk data cannot be recovered. The bucket is not deleted. On the next VM, pick the same bucket at launch, or mount it again, and the files are in the folder.

Re-uploading the same key or the same content is a new upload and is billed again. The charge is taken when the upload completes. Deleting a file does not refund that prepaid period. See [Pricing](/docs/storage/pricing/).

## Troubleshooting

`podstack storage mount` uses these exit codes. The message is printed as `Couldn't mount <bucket>: ...`.

| Code | What to do |
| --- | --- |
| 20 | The CLI is not signed in. On a Podstack machine it already is. Elsewhere run `podstack auth login`. |
| 21 | No bucket with that name is in this project. Check the name with `podstack storage ls`. |
| 22 | This command needs an administrator on the machine before it can attach the folder. |
| 23 | Setup did not finish. If there is no terminal, run the command again with `--yes`. |
| 24 | This machine cannot attach a bucket as a folder. Containers cannot; launch a VM, or use `push` and `pull`. |
| 30 | The folder is attached until this machine reboots. `--persist` could not keep it across a reboot. |
