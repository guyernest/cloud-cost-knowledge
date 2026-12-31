---
type: "CrossServicePattern"
title: "Azure: Choose Between Reservations, Savings Plans, Hybrid Benefit and Spot"
description: "Helps choose between Azure Reservations, the savings plan for compute, Azure Hybrid Benefit and Spot VMs, including the 2027 exchange change and the retired VM reservation series."
status: "unverified"
tags: ["azure", "cross-service", "prices-as-of-2026-12-28"]
verified:
  - {by: agent:okf-agent, at: 2026-12-30}
sources:
  - {title: "Issue #6", resource: "https://github.com/guyernest/cloud-cost-knowledge/issues/6"}
  - {title: "Azure savings plan for compute overview", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/savings-plan-overview"}
  - {title: "How the savings plan discount is applied", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/discount-application"}
  - {title: "Self-service exchanges and refunds for Azure Reservations", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/exchange-and-refund-azure-reservations"}
  - {title: "Manage legacy VM reservations after July 1, 2026", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/manage-legacy-vm-reservations-after-july-1-2026"}
  - {title: "Azure Reserved Virtual Machine Instances pricing", resource: "https://azure.microsoft.com/en-us/pricing/reserved-vm-instances/"}
  - {title: "Azure Hybrid Benefit", resource: "https://azure.microsoft.com/en-us/pricing/offers/hybrid-benefit"}
  - {title: "Azure Spot Virtual Machines pricing", resource: "https://azure.microsoft.com/en-us/pricing/spot/"}
tree_path: "cross-service/commitment-discounts"
aliases: ["Azure Reservations", "Azure reserved instances", "Azure savings plan for compute", "Azure Hybrid Benefit", "AHB", "Azure Spot VMs", "Azure commitment discounts"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-28"
---
**Also known as:** Azure Reservations, Azure reserved instances, Azure savings plan for compute, Azure Hybrid Benefit (AHB), Azure Spot VMs, Azure commitment discounts

*Prices as of 2026-12-28; check the Azure pricing page.*

*Unverified: the facts on this page were reported in issue #6 with the Microsoft sources listed below. They have not yet been checked against those sources. Every percentage is a maximum ("up to"); your actual discount depends on the region, VM series, term and payment option.*

Before you buy any commitment, remove waste and rightsize first (see [Azure: Remove Waste and Rightsize Before Committing](azure-cross-service-waste-and-rightsizing.md)). Then size each commitment to the clean baseline.

## The four options at a glance

| Option | Max discount | What it is | Use it for |
|--------|--------------|------------|------------|
| **Reservations** | up to 72% | A 1- or 3-year commitment to a specific resource. | Steady workloads that will run for the full 1 or 3 years. |
| **Savings plan for compute** | up to 65% | A 1- or 3-year commitment to a fixed hourly spend on eligible compute. | Steady compute spend that may change VM series, region or service. |
| **Azure Hybrid Benefit** | up to 80% for Windows Server, combined with a reservation | Reuses eligible Windows Server and SQL Server licences you already own. | Any workload where you have eligible licences. |
| **Spot VMs** | up to 90% | Spare Azure capacity that can be taken back at any time. | Interruptible work only. |

## Reservations

- Up to 72% off pay-as-you-go.
- Best for steady workloads you are sure will run for the whole 1- or 3-year term.

## Savings plan for compute

- Up to 65% off pay-as-you-go.
- You commit to an **hourly spend**, not to a specific resource.
- **Covers:** Virtual Machines, Dedicated Host, App Service, Azure Functions Premium, Container Instances and Container Apps.
- **Does not cover:** software (licence) costs, networking or storage.

**How reservations and the savings plan combine:** reservation discounts are applied first. The savings plan then covers the eligible usage that is left.

## Azure Hybrid Benefit

- Lets you reuse eligible Windows Server and SQL Server licences in Azure, so you do not pay for the licence again.
- It stacks with a reservation: Hybrid Benefit plus a reservation gives up to 80% off for Windows Server.
- The sources confirm only the combination with reservations. Whether Hybrid Benefit also combines with Spot VMs or with a savings plan is **not confirmed**; check before you count on it.

## Spot VMs

- Up to 90% off pay-as-you-go.
- Azure can evict a Spot VM at any time. Use Spot only for work that can be interrupted and restarted.

## Time-sensitive changes

**New reservations for savings-plan services lose exchanges from 2027-02-01.** From 2027-02-01, new reservations for services that savings plans cover (such as Virtual Machines, App Service and SQL Database) cannot be exchanged. Reservations bought before that date keep one final exchange.

This does not end all reservation exchanges. It applies only to reservations bought from 2027-02-01 for services that savings plans cover. Reservations for other services, such as Azure VMware Solution, are not affected.

**Some VM series lost reservations on 2026-07-01.** Since 2026-07-01:

- **One-year** reservations can no longer be bought or renewed for these VM series: Av2, Amv2, Bv1, D, Ds, Dv2, Dsv2, F, Fs, Fsv2, G, Gs, Ls and Lsv2.
- **Neither one-year nor three-year** reservations can be bought or renewed for Dv3, Dsv3, Ev3 and Esv3.
- Existing reservations for these series run to the end of their term. After that, the usage is billed at pay-as-you-go unless something else covers it, such as a savings plan or a move to a newer VM series.

## How to choose

1. Remove waste and rightsize first.
2. Apply **Azure Hybrid Benefit** wherever you have eligible Windows Server or SQL Server licences. It is confirmed to combine with reservations; combining it with Spot VMs or a savings plan is not confirmed.
3. Move interruptible work to **Spot VMs**.
4. For steady workloads you are sure will not change for the term, consider **Reservations**. Check first that the VM series can still be reserved, and remember that from 2027-02-01 new reservations for savings-plan services cannot be exchanged.
5. Cover the remaining steady compute spend with a **savings plan for compute**, which keeps working if you change VM series, region or service.

## See also

- [Azure: Remove Waste and Rightsize Before Committing](azure-cross-service-waste-and-rightsizing.md) (Azure waste removal)
- [AWS Savings Plans: Commit for Compute Discounts, the AWS version of this pattern](../../aws/cross-service/aws-cross-service-savings-plans.md) (Savings Plans)
