---
type: "ServiceGuide"
title: "Azure Managed Disks: Types, Unattached Disks and Snapshots"
description: "Helps cut an Azure disk bill through the disk type and size, disks without a machine and snapshots."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["azure", "managed-disks", "prices-as-of-2026-12-31"]
sources:
  - {title: "Select a disk type", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types"}
  - {title: "Understand Azure Disk Storage billing", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/disks-understand-billing"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
  - {title: "What are Azure Reservations?", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations"}
  - {title: "Delete a VM and attached resources", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/delete"}
  - {title: "Find and delete unattached disks", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/disks-find-unattached-portal"}
  - {title: "Cost recommendations in Azure Advisor", resource: "https://learn.microsoft.com/en-us/azure/advisor/advisor-reference-cost-recommendations"}
  - {title: "Create a snapshot of an Azure managed disk", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/snapshot-copy-managed-disk"}
  - {title: "Create an incremental snapshot", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots"}
  - {title: "Expand virtual hard disks on a Linux VM", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/linux/expand-disks"}
tree_path: "managed-disks/types-and-snapshots"
aliases: ["Azure managed disks", "Azure Disk Storage", "Azure disk snapshots"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Azure managed disks, Azure Disk Storage, Azure disk snapshots

*Prices as of 2026-12-31; check the Azure pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What a disk charges for

| Disk type | What you pay for |
|---|---|
| Standard HDD | Provisioned size and transactions |
| Standard SSD | Performance tier and transactions |
| Premium SSD | Performance tier, and transactions only with on-demand bursting |
| Premium SSD v2 | Provisioned capacity, plus IOPS and throughput above the baseline |
| Ultra Disk | Provisioned capacity, IOPS and throughput |

- A disk is billed for its provisioned size, not for the data on it.
- For Standard HDD, Standard SSD and Premium SSD, the size is rounded up to the next offered size.
- For example, a 200-GiB Standard SSD is billed as an E15 disk of 256 GiB.
- The monthly price is prorated by the hour.
- For Standard SSD and Standard HDD, there is an hourly limit on the transactions that are billed.
- Premium SSD v2 includes 3,000 IOPS and 125 MB/s at no extra charge.

## The same size on three types

East US, US dollars, locally redundant storage (LRS), each disk 128 GiB.

| Disk | Price per month | Price per 10,000 transactions |
|---|---|---|
| Premium SSD P10 | $19.71 | none without on-demand bursting |
| Standard SSD E10 | $9.60 | $0.002 |
| Standard HDD S10 | $5.888 | $0.0005 |

A transaction is up to 16 KiB on Standard HDD and up to 256 KiB on Standard SSD, and a larger operation counts as several.

Standard SSD suits web servers, lightly used applications and development and test machines. Premium SSD v2 is generally less costly than Premium SSD and performs better, but it can't be an OS disk. Standard HDD can no longer be used for OS disks from September 8, 2028.

## Disks without a machine

- Deleting a VM may leave its disks behind, and you continue to pay for them.
- In the Azure portal, such a disk shows the state Unattached.
- Azure Advisor has a preview recommendation that lists disks that are not attached.
- Deleting a disk can't be undone, so take a snapshot first if you might need the data.

## Snapshots

- A snapshot is billed separately from its disk, on the used size of the data.
- A snapshot exists independently of its disk, so deleting the disk does not end the snapshot charge.
- A full snapshot can be kept on Standard HDD or Premium SSD storage.
- An incremental snapshot holds only the changes since the last one, and the first is a full copy.
- Incremental snapshots are kept on Standard HDD storage, whatever the type of the disk.

Snapshot prices are for East US, in US dollars.

| Snapshot storage, LRS | Price per GB per month | A snapshot with 100 GB of data |
|---|---|---|
| Standard HDD | $0.05 | $5.00 |
| Premium SSD | $0.132 | $13.20 |

## What to change

1. Delete unattached disks that nobody needs.
2. Move disks of development and test machines from Premium SSD to Standard SSD if the performance is enough.
3. Keep snapshots on Standard storage and delete old ones.
4. Plan the size before you grow a disk, because you can't shrink it.

## Smaller traps

- A disk reservation covers only Premium SSD disks of P30 size or larger.
- If you enable Ultra Disk support on a VM and attach no Ultra Disk, you pay a reservation charge for each vCPU.

## When not to do it

- Do not move a disk with a busy database to a slower type to save money.
- Do not delete a snapshot that is your only copy of the data.

## Cost Coach

Cost Coach reads your Azure costs by service, resource group and region, and does not list your disks.

## Sources

- [Select a disk type](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types)
- [Understand Azure Disk Storage billing](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-understand-billing)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)
- [What are Azure Reservations?](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)
- [Delete a VM and attached resources](https://learn.microsoft.com/en-us/azure/virtual-machines/delete)
- [Find and delete unattached disks](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-find-unattached-portal)
- [Cost recommendations in Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-reference-cost-recommendations)
- [Create a snapshot of an Azure managed disk](https://learn.microsoft.com/en-us/azure/virtual-machines/snapshot-copy-managed-disk)
- [Create an incremental snapshot](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots)
- [Expand virtual hard disks on a Linux VM](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/expand-disks)

## See also

- [Azure Virtual Machines: Sizes, States and Schedules](../virtual-machines/azure-virtual-machines-sizes-and-states.md) (Azure Virtual Machines)
- [Azure: Remove Waste and Rightsize Before Committing](../cross-service/azure-cross-service-waste-and-rightsizing.md) (Azure waste removal)
