---
title: Pricing
description: "Every Podstack Storage upload is billed for the 30-day minimum, including replacements. The charge is taken when the upload completes. An unpaid charge disables the bucket and data is kept for 5 days. No ingress, egress, or transfer fees."
weight: 50
keywords:
  - GB-day
  - storage pricing
  - prepaid storage
  - minimum storage duration
---

# Pricing

Every upload is billed for the 30-day minimum, including replacements. Re-uploading the same key or the same content is a new upload and is billed again. The charge is taken when the upload completes. Deleting a file does not refund that prepaid period.

The rate is shown per GB-day and per GB-month. No ingress, egress, or transfer fees. There is no minimum object size charge.

The rate on the [Storage](https://podstack.ai/app/storage) page is the one that applies. India is shown in INR. Every other location is shown in USD. These docs do not copy the rate. `podstack storage ls` and `podstack storage usage` print the USD figures the API returns for the project. Charges come out of the project [wallet](/docs/billing/wallet/).

## What the console shows

Each bucket shows:

- Stored GB
- The rate
- The prepaid amount charged this month

The usage table lists each upload, the stored GB, the prepaid amount charged, and a link to that charge in the wallet ledger at [Billing](https://podstack.ai/app/billing).

```sh
podstack storage ls
podstack storage usage
podstack storage usage datasets
```

```python
from podstack import Podstack

with Podstack() as client:
    bill = client.usage(bucket="datasets")
    print(bill["stored_gb"], bill["usd_per_gb_day"], bill["month_cost_usd"])
    print(client.storage_history(bucket="datasets"))
```

## 30-day minimum

Every upload is billed for the 30-day minimum, including replacements. Re-uploading the same key or the same content is a new upload and is billed again. The charge is taken when the upload completes.

If the wallet cannot cover the full charge and the balance is above zero, the available balance is deducted, the rest stays owed, and the next top-up pays what is owed. If the balance is zero or an amount stays owed, the bucket is disabled at once. The data stays stored for 5 days, and the customer cannot read, write, list, or delete it. Access is restored automatically when the owed amount is paid. After 5 days the data may be deleted.

`podstack storage rm` says the prepaid period is not refunded and waits for confirmation in a terminal. Without a terminal it refuses to delete unless you pass `--yes`. The console delete dialog says the prepaid period is not refunded before it removes anything.

```sh
podstack storage rm datasets weights/model.bin
podstack storage rm datasets weights/model.bin --yes
```

`client.quote_delete("datasets", keys=["weights/model.bin"])` confirms that deleting does not refund the prepaid period and does not delete. `quote_upload` estimates the prepaid charge of a number of bytes and does not upload.

Deleting a file does not refund that prepaid period. The bucket itself remains until you delete it, including after every GPU instance that used it is gone. See [Mount](/docs/storage/mount/).
