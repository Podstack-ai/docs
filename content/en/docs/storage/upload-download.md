---
title: Upload and download
description: "Upload and download Podstack Storage with podstack storage push, the AWS CLI, rclone, boto3, and presigned URLs."
weight: 30
keywords:
  - podstack storage push
  - aws s3 cp
  - rclone
  - boto3
  - presigned URL
---

# Upload and download

The endpoint is `https://storage.podstack.ai`. Sign with the bucket's region. The examples use Singapore (`ap-southeast-1`) and a storage access key prefixed `PS`. Create both in the [quickstart](/docs/storage/quickstart/).

Set path-style addressing so the host stays `storage.podstack.ai`.

```sh
export AWS_ACCESS_KEY_ID="PS..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="ap-southeast-1"
aws configure set default.s3.addressing_style path
```

## CLI upload

CLI 1.3.0 uploads one file with `podstack storage push`. CLI 1.4.0 also uploads a directory with `--recursive` and downloads with `podstack storage pull`. Both use your `ps_live_` login. `push` quotes the prepaid charge, uploads, and prints the object key and the byte count. Every upload is billed for the 30-day minimum, including replacements. Re-uploading the same key or the same content is a new upload and is billed again. The charge is taken when the upload completes.

```sh
podstack storage push datasets weights/model.bin ./model.bin
podstack storage push datasets weights ./data --recursive
podstack storage pull datasets/weights/model.bin ./model.bin
```

The table output prints the estimated prepaid charge, then the rate, then `Uploaded weights/model.bin to datasets` and the byte count. The amounts come from the API for that file. `pull` prints `Downloaded weights/model.bin to ./model.bin` and the byte count. A directory download uses `--recursive`. Attaching the bucket as a folder is on [Mount](/docs/storage/mount/).

`podstack storage rm datasets weights/model.bin` says the prepaid period is not refunded and waits for confirmation. `--yes` confirms it. Omit the key to delete the bucket. See [Pricing](/docs/storage/pricing/).

## AWS CLI

```sh
aws s3 cp ./model.bin s3://datasets/weights/model.bin --endpoint-url https://storage.podstack.ai
aws s3 sync ./data s3://datasets/data --endpoint-url https://storage.podstack.ai

aws s3 cp s3://datasets/weights/model.bin ./model.bin --endpoint-url https://storage.podstack.ai
aws s3 sync s3://datasets/data ./data --endpoint-url https://storage.podstack.ai
aws s3 ls s3://datasets --endpoint-url https://storage.podstack.ai
```

Add `--region ap-southeast-1` when `AWS_DEFAULT_REGION` is not already the bucket's region.

## rclone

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
rclone copy ./data podstack:datasets/data --progress
rclone copy podstack:datasets/data ./data --progress
```

## boto3

```python
import boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://storage.podstack.ai",
    aws_access_key_id="PS...",
    aws_secret_access_key="...",
    region_name="ap-southeast-1",
    config=Config(s3={"addressing_style": "path"}),
)

s3.upload_file("model.bin", "datasets", "weights/model.bin")
s3.download_file("datasets", "weights/model.bin", "model.bin")
```

The Python SDK methods `quote_upload` and `usage` talk to `https://podstack.ai/api/v1` with a `ps_live_` key. They do not send object bytes. Use boto3, rclone, the AWS CLI, or `podstack storage push` for the bytes.

## Presigned URLs

A presigned URL is a normal SigV4 query string. It can last up to 7 days. After that the signature is rejected.

```python
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "datasets", "Key": "weights/model.bin"},
    ExpiresIn=3600,
)
```

```sh
aws s3 presign s3://datasets/weights/model.bin \
  --endpoint-url https://storage.podstack.ai \
  --region ap-southeast-1 \
  --expires-in 3600
```

Use `put_object` the same way when the URL should accept an upload.

## Console

Open the bucket on [Storage](https://podstack.ai/app/storage). Enter an object key, choose a file, and click **Upload**. The button reads **Uploading…** until the request finishes, and the notice includes the estimated prepaid charge when the quote returns one. The charge is taken when the upload completes. **Download** saves that object. **Delete** says the prepaid period is not refunded before it removes anything.
