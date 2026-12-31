---
type: "ServiceGuide"
title: "Azure Blob Storage: Access Tiers and Lifecycle Rules"
description: "Helps cut an Azure Blob Storage bill through access tiers, lifecycle rules and the redundancy choice."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["azure", "blob-storage", "prices-as-of-2026-12-31"]
sources:
  - {title: "Access tiers for blob data", resource: "https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
  - {title: "Lifecycle management overview", resource: "https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview"}
  - {title: "Blob rehydration from the archive tier", resource: "https://learn.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-overview"}
  - {title: "Data redundancy in Azure Storage", resource: "https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy"}
  - {title: "Azure Storage reserved capacity", resource: "https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-reserved-capacity"}
  - {title: "What are Azure Reservations?", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations"}
tree_path: "blob-storage/tiers"
aliases: ["Azure Blob Storage", "Azure blob access tiers", "Azure blob lifecycle rules"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Azure Blob Storage, Azure blob access tiers, Azure blob lifecycle rules

*Prices as of 2026-12-31; check the Azure pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

- The cooler the tier, the less a stored gigabyte costs and the more a read operation costs.
- Cool, Cold and Archive also charge per gigabyte for reading data.
- Only block blobs can be given an access tier.
- A smart tier can move data between Hot, Cool and Cold by itself, based on how it is used.

| Tier | Minimum days | Can be read at once |
|---|---|---|
| Hot | none | yes |
| Cool | 30 | yes |
| Cold | 90 | yes |
| Archive | 180 | no |

## Prices in East US

US dollars, general-purpose v2 accounts, locally redundant storage (LRS). The stored price of Hot is the first price step, which ends at 51,200 GB.

| Tier | Stored, per GB per month | Write operations, per 10,000 | Read operations, per 10,000 | Data retrieval, per GB |
|---|---|---|---|---|
| Hot | $0.0208 | $0.05 | $0.004 | none |
| Cool | $0.0152 | $0.10 | $0.01 | $0.01 |
| Cold | $0.0036 | $0.18 | $0.10 | $0.03 |
| Archive | $0.00099 | $0.10 | $5.00 | $0.02 |

The Archive read and retrieval prices are for standard priority, and high priority costs more.

## 1,000 GB for a month

The example assumes 1,000 GB in East US that stay for a whole month, priced in US dollars, and it leaves out the operations.

| Tier | Storing it | Reading all of it once | Both together |
|---|---|---|---|
| Hot | $20.80 | $0.00 | $20.80 |
| Cool | $15.20 | $10.00 | $25.20 |
| Cold | $3.60 | $30.00 | $33.60 |

In this example, data that is all read once a month is cheapest in Hot.

## Early deletion and tier changes

- A blob that is deleted, overwritten or moved before the minimum days pays an early deletion charge for the days that are left.
- For example, a blob moved to Cool and deleted after 21 days pays for 9 more days.
- With soft delete on, a blob counts as deleted only when the soft delete period has ended.
- The Cool and Cold minimums apply to general-purpose v2 accounts, not to the older Blob Storage accounts.
- A move to a cooler tier is billed as a write operation in the new tier.
- A move to a warmer tier is billed as a read and data retrieval in the old tier.
- Changing the default tier of a general-purpose v2 account changes every blob that has no tier of its own, and you are charged for it.

## Archive

- A blob in Archive must be rehydrated to another tier before it can be read.
- Standard priority can take up to 15 hours for objects under 10 GB, and high priority costs more.
- Accounts with ZRS, GZRS or RA-GZRS can't use the Archive tier.

## Lifecycle rules

- A lifecycle policy moves or deletes blobs by when they were created, last changed or last read.
- Rules on the last read need access time tracking, and updates of that time are billed.
- The policy itself is free, you pay the operations that move blobs, and delete operations are free.
- A new or changed rule can take up to 24 hours to start.
- Lifecycle rules can't bring a blob back from Archive.

## Redundancy

| Option | What it copies |
|---|---|
| LRS | Within one datacenter of the region |
| ZRS | Across three or more availability zones of the region |
| GRS | LRS in the region, then a copy to a second region |
| GZRS | ZRS in the region, then a copy to a second region |

In East US, in US dollars, hot data stored in the first price step costs $0.0208 per GB per month with LRS, $0.026 with ZRS and $0.0458 with GRS.

Redundancy does not protect against deletion or overwriting, because every copy changes with it.

## What to change

1. Find data that nobody reads and set a lifecycle rule that moves it to a cooler tier.
2. Delete blobs that have no more use, with a lifecycle rule.
3. Choose the redundancy that the data needs, not the one with the most copies.
4. Consider reserved capacity for steady data of at least 100 TiB, which covers storage but not transactions or bandwidth, and is offered for Hot, Cool and Archive.

## When not to do it

- Do not move data to a cooler tier if you read it often or will delete it soon.
- Do not use Archive for data that you need at once.

## Cost Coach

Cost Coach reads your Azure costs by service, resource group and region, and does not look at your blobs.

## Sources

- [Access tiers for blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)
- [Lifecycle management overview](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
- [Blob rehydration from the archive tier](https://learn.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-overview)
- [Data redundancy in Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Azure Storage reserved capacity](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-reserved-capacity)
- [What are Azure Reservations?](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)

## See also

- [Azure Managed Disks: Types, Unattached Disks and Snapshots](../managed-disks/azure-managed-disks-types-and-snapshots.md) (Azure managed disks)
- [Azure: Choose Between Reservations, Savings Plans, Hybrid Benefit and Spot](../cross-service/azure-cross-service-commitment-discounts.md) (Azure Reservations)
