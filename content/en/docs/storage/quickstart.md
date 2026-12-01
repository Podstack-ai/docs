---
title: Quickstart
description: "Create a Podstack Storage bucket, choose a region, and create a PS storage access key from the console, the CLI, or the Python SDK."
weight: 20
keywords:
  - create bucket
  - storage region
  - PS access key
  - podstack storage mb
---

# Quickstart

Open [Storage](https://podstack.ai/app/storage). A bucket has a name and a region. The region is fixed when you create the bucket. The default is Singapore (`ap-southeast-1`).

Bucket names are 3 to 63 characters: lowercase letters, numbers, dots, and hyphens. They start and end with a letter or number. A name cannot be an IP address, start with `xn--`, or contain `..`, `.-`, or `-.`.

## Regions

`podstack storage regions` and `client.storage_regions()` list the regions that are on, with the GB-day rate for each. The console dropdown shows the same list. Use the region id. Two regions can share a display name. The catalogue is:

| Region id | Name |
| --- | --- |
| `us-east-1` | N. Virginia |
| `us-east-2` | N. Virginia |
| `us-central-1` | Texas |
| `us-west-1` | Oregon |
| `us-west-2` | San Jose |
| `ca-central-1` | Toronto |
| `eu-central-1` | Amsterdam |
| `eu-central-2` | Frankfurt |
| `eu-west-1` | United Kingdom |
| `eu-west-2` | Paris |
| `eu-west-3` | United Kingdom |
| `eu-south-1` | Milan |
| `ap-northeast-1` | Tokyo |
| `ap-northeast-2` | Osaka |
| `ap-southeast-1` | Singapore (default) |
| `ap-southeast-2` | Sydney |

Sign with the bucket's region. The endpoint stays `https://storage.podstack.ai`.

## Console

On [Storage](https://podstack.ai/app/storage), under **New bucket**:

1. Enter a name, such as `datasets`.
2. Pick a region. Each option shows the name and the rate per GB-day.
3. Click **Create bucket**.

## CLI

`podstack storage` uses the same `ps_live_` login as the rest of the CLI. Install CLI 1.3.0 or newer. See [Authentication](/docs/cli/authentication/).

```sh
podstack storage regions
podstack storage mb datasets --region ap-southeast-1
podstack storage ls
```

`mb` is create. `--region` is a region id from `podstack storage regions`. In a terminal, omitting `--region` asks you to pick one. A script has to pass `--region`.

`podstack storage regions --region ap-southeast-1` prints that region and skips the prompt.

`--json` prints the API response as JSON. `--output json` does the same.

## Python SDK

Install podstack 1.11.0 or newer. The client uses `PODSTACK_API_KEY`, the same way as the rest of the [Python SDK](/docs/sdk/authentication/). `AsyncPodstack` has the same method names.

```python
from podstack import Podstack

with Podstack() as client:
    print(client.storage_regions())
    client.create_bucket("datasets", region="ap-southeast-1")
    print(client.storage_buckets())
```

`create_bucket` sends `region` only when you pass it. Omit it and the API uses the default region, Singapore (`ap-southeast-1`).

`storage_regions`, `storage_buckets`, `usage`, `storage_history`, `quote_upload`, and `quote_delete` read or quote. Upload the bytes with the [CLI or an S3 client](/docs/storage/upload-download/).

```python
with Podstack() as client:
    print(client.quote_upload("datasets", 1048576))
    bill = client.usage(bucket="datasets")
    print(bill["stored_gb"], bill["usd_per_gb_day"], bill["month_cost_usd"])
```

`usage(bucket="datasets")` returns that bucket's `stored_gb`, `usd_per_gb_day`, `usd_per_gb_month`, `month_cost_usd`, `projected_month_usd`, and `early_delete` lines with the object key and `days_remaining`. `storage_buckets()` lists every bucket. `storage_history(bucket=None)` is the daily series; pass `bucket` to limit it to one bucket.

## Access keys

A storage access key id starts with `PS`. The secret is shown once. Use that pair as the SigV4 credentials (`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`). A `ps_live_` key does not sign storage requests.

On [Storage](https://podstack.ai/app/storage), under **Access keys**:

1. Enter a name. Leave it blank and the console uses `default`.
2. Click **Create key**.
3. Copy the secret from the line that says it is shown once.
4. The list keeps the name and the `PS` access key id. **Revoke** turns that key off.

Create a key before you [launch a machine with a bucket attached](/docs/storage/mount/). The launch copies the newest key that is not revoked into the machine. With no key, the machine still receives the bucket name, region, and endpoint, and it does not receive a secret.
