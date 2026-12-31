---
type: "CrossServicePattern"
title: "Azure: Choose Between Reservations, Savings Plans, Hybrid Benefit and Spot"
description: "Helps choose between Azure Reservations, the savings plan for compute, Azure Hybrid Benefit and Spot VMs, and shows which exchanges and reservations are ending."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["azure", "cross-service", "prices-as-of-2026-12-31"]
sources:
  - {title: "What are savings plans?", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/savings-plan-overview"}
  - {title: "How a savings plan discount is applied", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/discount-application"}
  - {title: "Decide between a savings plan and a reservation", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation"}
  - {title: "What are Azure Reservations?", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations"}
  - {title: "Self-service exchanges and refunds for Azure Reservations", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/exchange-and-refund-azure-reservations"}
  - {title: "Transition guide for retired Azure Reserved VM Instances", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/manage-legacy-vm-reservations-after-july-1-2026"}
  - {title: "Azure Reserved Virtual Machine Instances pricing", resource: "https://azure.microsoft.com/en-us/pricing/offers/reservations/vm-instances"}
  - {title: "Azure Hybrid Benefit", resource: "https://azure.microsoft.com/en-us/pricing/offers/hybrid-benefit"}
  - {title: "Azure Spot Virtual Machines", resource: "https://azure.microsoft.com/en-us/products/virtual-machines/spot/"}
  - {title: "About Azure Spot Virtual Machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms"}
tree_path: "cross-service/commitment-discounts"
aliases: ["Azure Reservations", "Azure reserved instances", "Azure savings plan for compute", "Azure Hybrid Benefit", "AHB", "Azure Spot VMs", "Azure commitment discounts"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Azure Reservations, Azure reserved instances, Azure savings plan for compute, Azure Hybrid Benefit (AHB), Azure Spot VMs, Azure commitment discounts

*Prices as of 2026-12-31; check the Azure pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## The four options at a glance

| Option | Largest discount Microsoft names | What it is | Use it for |
|---|---|---|---|
| Reservations | up to 72% | A one-year or three-year plan for a specific product | Stable workloads that run continuously |
| Savings plan for compute | up to 65% | A fixed hourly spend for one year or three years | Workloads that change |
| Azure Hybrid Benefit | up to 80% for Windows Server, combined with a reservation | Use of licenses and Linux subscriptions that you already have | Workloads with eligible licenses |
| Spot VMs | up to 90% | Unused capacity that Azure can take back | Work that can be interrupted |

Each percentage is a maximum, and your discount can be lower.

## Reservations

- The discount applies to usage that matches what you bought, such as SKU, region and scope.
- With instance size flexibility, a VM reservation also applies to other sizes in the same size group and region.
- A reservation changes your bill, not how your resources run.
- A virtual machine reservation covers compute only, not Windows or other software, networking or storage.
- You can pay up front or monthly, and the total cost is the same.
- You can refund most reservations, but canceled commitments can't exceed 50,000 USD in a 12-month rolling window for a billing profile or enrollment.
- Microsoft charges no early termination fee now, and says there might be a 12% fee for cancellations in the future.

## Savings plan for compute

- You commit to a fixed hourly spend, not to a specific resource.
- Commitment that you do not use in an hour expires and does not roll over.
- Usage above the commitment is billed at pay-as-you-go rates.
- You can't cancel or refund a savings plan.
- Only organizations with an Enterprise Agreement, a Microsoft Customer Agreement or a Microsoft Partner Agreement can buy one.
- It covers services such as Virtual Machines, Dedicated Host, App Service, the Azure Functions premium plan, Container Instances and Container Apps.
- It does not cover software, networking or storage charges.
- Where a reservation and a savings plan both fit, Azure applies the reservation first.
- By default a savings plan does not renew automatically.

## Azure Hybrid Benefit

- It applies to Windows Server and SQL Server licenses with active Software Assurance or a qualifying subscription.
- It also applies to Red Hat and SUSE Linux subscriptions.
- You use a Windows Server or SQL Server license either on-premises or in the cloud, except for 180 days of migration allowance while you migrate servers.
- When your Software Assurance or subscription ends, you must remove the benefit from your Windows and SQL Server resources.
- Microsoft says you might be able to cover license costs with Azure Hybrid Benefit next to a savings plan.

## Spot VMs

- Azure evicts a Spot VM when it needs the capacity back, with 30 seconds' notice.
- It also evicts the VM when the price goes above the maximum price that you set.
- There is no SLA for Spot VMs.
- The default eviction policy deallocates the VM, and you still pay for its disks.
- The delete policy removes the VM together with its disks.
- B-series sizes can't be used as Spot VMs.
- You can't convert an existing VM into a Spot VM.

## Changes that limit reservations

**Exchanges.** Reservations bought after February 1, 2027 can't be exchanged if savings plans support the service, such as Virtual Machines, App Service or SQL Database. Reservations bought before February 1, 2027 keep the right to one final exchange. Reservations for services that savings plans don't cover, such as Azure VMware Solution, are not affected. Deprecated products that are nearing their end and clouds without savings plans are excluded as well.

**Older VM series.** Since July 1, 2026 you can't buy or renew one-year reservations for the Av2, Amv2, Bv1, D, Ds, Dv2, Dsv2, F, Fs, Fsv2, G, Gs, Ls and Lsv2 series. For Dv3, Dsv3, Ev3 and Esv3 you can buy or renew neither one-year nor three-year reservations. Existing reservations run to the end of their term. After that the usage is billed at pay-as-you-go rates unless something else covers it, such as a savings plan.

## How to choose

1. Remove unused and oversized resources before you buy a discount, because discounts lower rates, not waste.
2. Apply Azure Hybrid Benefit where you have eligible licenses.
3. Move work that can be interrupted to Spot VMs.
4. Buy reservations only for stable workloads whose configuration is unlikely to change.
5. Cover other steady compute spend with a savings plan.

Before you reserve, check that the VM series can still be reserved. Do not commit for a workload that you expect to stop within the term.

## Sources

- [What are savings plans?](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/savings-plan-overview)
- [How a savings plan discount is applied](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/discount-application)
- [Decide between a savings plan and a reservation](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation)
- [What are Azure Reservations?](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)
- [Self-service exchanges and refunds for Azure Reservations](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/exchange-and-refund-azure-reservations)
- [Transition guide for retired Azure Reserved VM Instances](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/manage-legacy-vm-reservations-after-july-1-2026)
- [Azure Reserved Virtual Machine Instances pricing](https://azure.microsoft.com/en-us/pricing/offers/reservations/vm-instances)
- [Azure Hybrid Benefit](https://azure.microsoft.com/en-us/pricing/offers/hybrid-benefit)
- [Azure Spot Virtual Machines](https://azure.microsoft.com/en-us/products/virtual-machines/spot/)
- [About Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)

## See also

- [Azure: Remove Waste and Rightsize Before Committing](azure-cross-service-waste-and-rightsizing.md) (Azure waste removal)
- [AWS Savings Plans: Commit for Compute Discounts, the AWS version of this pattern](../../aws/cross-service/aws-cross-service-savings-plans.md) (Savings Plans)
