---
title: Storage
description: "S3-compatible object storage at https://storage.podstack.ai. SigV4, access keys prefixed PS. Every upload is billed for the 30-day minimum, including replacements."
weight: 25
aliases:
  - /docs/storage/object-storage/
  - /docs/sdk/storage/
keywords:
  - Global Drive
  - object storage
  - S3
  - SigV4
  - GB-day
  - storage.podstack.ai
---

# Storage

Podstack Storage is S3-compatible object storage. The console and podstack.ai call it **Global Drive**. The endpoint is `https://storage.podstack.ai`. Clients sign requests with SigV4. A storage access key id is prefixed `PS`.

{{< blockquote "warning" >}}
**⚠️** **Instance disks are deleted and cannot be recovered.** An instance's local disk is deleted when the instance is terminated for any reason, including a manual delete, a low wallet balance, or host reclaim. Store critical data on Global Drive, which persists independently of instances. That includes models, weights, datasets, checkpoints, outputs, and uploads. See [Upload and download](/docs/storage/upload-download/), [Mount](/docs/storage/mount/), and the [Quickstart](/docs/storage/quickstart/). Use Trusted instances (also shown as Secured) for long-running jobs. Keep enough [wallet balance](/docs/billing/wallet/) for the planned run time.
{{< /blockquote >}}

A bucket lives in Storage. The disk on a GPU instance is separate. Terminating that instance, an off schedule, and a deletion rule delete the instance disk. They leave buckets in place. See [Disk and network](/docs/gpu-cloud/disk-and-network/) and [Mount](/docs/storage/mount/).

## Endpoint

| | |
| --- | --- |
| Endpoint | `https://storage.podstack.ai` |
| API | S3-compatible |
| Signing | SigV4 |
| Access key id | Prefixed `PS` |
| Default region | Singapore (`ap-southeast-1`) |

The endpoint is always `https://storage.podstack.ai`. The signing region is the bucket's region. Use path-style addressing so every request stays on that host.

A `ps_live_` key calls `https://podstack.ai/api/v1`. That is the CLI and the [Python SDK](/docs/sdk/authentication/). Storage requests use the access key prefixed `PS`.

## In this section

- [Quickstart](/docs/storage/quickstart/) — create a bucket, pick a region, and create a storage access key. Console, CLI 1.3.0, and Python SDK 1.11.0.
- [Upload and download](/docs/storage/upload-download/) — `podstack storage push` and `pull`, the AWS CLI, rclone, boto3, and presigned URLs.
- [Mount](/docs/storage/mount/) — pick a bucket when you launch a VM and read it at `/workspace/storage`, or attach another bucket on a VM with `podstack storage mount` in CLI 1.4.0. Containers and jobs cannot mount buckets.
- [Pricing](/docs/storage/pricing/) - every upload is billed for the 30-day minimum, including replacements. No ingress or egress fees.
