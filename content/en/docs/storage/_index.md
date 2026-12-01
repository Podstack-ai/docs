---
title: Storage
description: "S3-compatible object storage at https://storage.podstack.ai. SigV4, access keys prefixed PS, billed per GB-day."
weight: 25
aliases:
  - /docs/storage/object-storage/
  - /docs/sdk/storage/
keywords:
  - object storage
  - S3
  - SigV4
  - GB-day
  - storage.podstack.ai
---

# Storage

Podstack Storage is S3-compatible object storage. The endpoint is `https://storage.podstack.ai`. Clients sign requests with SigV4. Access keys are prefixed `PS`.

Open [Storage](https://podstack.ai/app/storage). A bucket lives in Storage. The disk on a GPU instance is separate, and terminating that instance leaves buckets in place. See [Disk and network](/docs/gpu-cloud/disk-and-network/).

## Endpoint

| | |
| --- | --- |
| Endpoint | `https://storage.podstack.ai` |
| API | S3-compatible |
| Signing | SigV4 |
| Access key id | Prefixed `PS` |

The endpoint is always `https://storage.podstack.ai`. The signing region is the bucket's region.

A storage access key id is prefixed `PS`. Use that id and its secret as the SigV4 credentials. A `ps_live_` key calls `https://podstack.ai/api/v1`. Storage requests use the access key prefixed `PS`.

## Regions

You choose the region when you create a bucket. The default is Singapore (`ap-southeast-1`).

- `us-east-1`
- `us-east-2`
- `us-central-1`
- `us-west-1`
- `us-west-2`
- `ca-central-1`
- `eu-central-1`
- `eu-central-2`
- `eu-west-1`
- `eu-west-2`
- `eu-west-3`
- `eu-south-1`
- `ap-northeast-1`
- `ap-northeast-2`
- `ap-southeast-1`
- `ap-southeast-2`

Sign with the bucket's region. The endpoint stays `https://storage.podstack.ai`.

## Pricing

You pay for storage. The charge is stored gigabytes times the GB-day rate. The console shows that rate per GB-day and per GB-month.

No ingress or egress fees.

Minimum storage duration: 30 days.

Objects deleted or replaced before 30 days are billed for the remaining days at the same GB-day rate. There is no minimum object size charge.

The rate on the Storage page is the one that applies. India is shown in INR. Every other location is shown in USD. These docs do not copy the rate. Charges come out of the project [wallet](/docs/billing/wallet/).

## Console

The Storage page shows:

- Stored GB
- The rate per GB-day and per GB-month
- Cost so far this month
- Projected month cost
- Early-delete lines, each with the object key and the days remaining

Daily usage links to the wallet ledger.

## CLI

`podstack storage` uses the same login as the rest of the CLI. See [Authentication](/docs/cli/authentication/).

| Command | What it does |
| --- | --- |
| `podstack storage ls` | List buckets. |
| `podstack storage usage` | Usage for the project. |
| `podstack storage usage [bucket]` | Usage for one bucket. |
| `podstack storage rm` | Delete. Prints the early-delete charge and waits for confirmation. |
| `podstack storage push` | Upload. Prints the estimated added monthly cost. |

`podstack storage rm` confirms the early-delete charge before it deletes. `--yes` confirms that charge.

`--json` prints the result as JSON.

```sh
podstack storage ls
podstack storage ls --json
podstack storage usage
podstack storage usage my-bucket
podstack storage usage --json
podstack storage push
podstack storage rm
podstack storage rm --yes
```

## Python

`client.usage(bucket=None)` reads usage. Omit `bucket` for the project. Pass a bucket name for one bucket.

```python
from podstack import Podstack

with Podstack() as client:
    print(client.usage())
    print(client.usage(bucket="my-bucket"))
```

The client uses `PODSTACK_API_KEY`, the same way as the rest of the [Python SDK](/docs/sdk/authentication/). Storage mounts and SigV4 calls use the access key prefixed `PS`.

## Mount with rclone

Point rclone at `https://storage.podstack.ai`. Set `region` to the bucket's region. The example uses the default, Singapore (`ap-southeast-1`). `force_path_style` keeps every request on that endpoint.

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
rclone mount podstack:my-bucket /mnt/podstack
```

`access_key_id` is the storage access key prefixed `PS`.
