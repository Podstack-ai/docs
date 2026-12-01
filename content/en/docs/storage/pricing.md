---
title: Pricing
description: "Podstack Storage is billed per GB-day. No ingress, egress, or transfer fees. Minimum storage duration is 30 days."
weight: 50
keywords:
  - GB-day
  - storage pricing
  - early delete
  - minimum storage duration
---

# Pricing

You pay for storage. The charge is stored gigabytes times the GB-day rate. The console shows that rate per GB-day and per GB-month.

No ingress, egress, or transfer fees. There is no minimum object size charge.

The rate on the [Storage](https://podstack.ai/app/storage) page is the one that applies. India is shown in INR. Every other location is shown in USD. These docs do not copy the rate. `podstack storage ls` and `podstack storage usage` print the USD figures the API returns for the project. Charges come out of the project [wallet](/docs/billing/wallet/).

## What the console shows

Each bucket shows:

- Stored GB
- The rate per GB-day and per GB-month
- Cost so far this month
- Projected month cost
- Early-delete lines, each with the object key and the days remaining

The usage table lists each day, the stored GB, the early-delete GB, the cost, and a link to that charge in the wallet ledger at [Billing](https://podstack.ai/app/billing).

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
    for line in bill.get("early_delete", []):
        print(line.get("key"), line.get("days_remaining"))
    print(client.storage_history(bucket="datasets"))
```

## 30-day minimum

Minimum storage duration: 30 days.

An object deleted or replaced before 30 days is billed for the remaining days at the same GB-day rate. Replacing an object key is a delete of the previous bytes.

`podstack storage rm` prints the early-delete charge and waits for confirmation in a terminal. Without a terminal it refuses to delete unless you pass `--yes`. The console delete dialog shows the same charge, the object keys, and the days left before it removes anything.

```sh
podstack storage rm datasets weights/model.bin
podstack storage rm datasets weights/model.bin --yes
```

`client.quote_delete("datasets", keys=["weights/model.bin"])` returns that quote and does not delete. `quote_upload` estimates the added monthly cost of a number of bytes and does not upload.

Keeping the object until the 30 days have passed avoids the early-delete charge. The bucket itself remains until you delete it, including after every GPU instance that used it is gone. See [Mount](/docs/storage/mount/).
