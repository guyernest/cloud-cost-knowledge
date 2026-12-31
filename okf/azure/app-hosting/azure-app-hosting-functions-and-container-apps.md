---
type: "ServiceGuide"
title: "Azure Functions and Container Apps: What Runs and What Is Billed"
description: "Helps choose a hosting plan by what it charges while idle, what is free and when a machine costs less."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["azure", "app-hosting", "prices-as-of-2026-12-31"]
sources:
  - {title: "Azure Functions scale and hosting", resource: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale"}
  - {title: "Azure Functions Flex Consumption plan hosting", resource: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"}
  - {title: "Azure Functions Premium plan", resource: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan"}
  - {title: "Azure Functions Dedicated hosting", resource: "https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan"}
  - {title: "Azure Functions pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/functions/"}
  - {title: "Billing in Azure Container Apps", resource: "https://learn.microsoft.com/en-us/azure/container-apps/billing"}
  - {title: "Scaling in Azure Container Apps", resource: "https://learn.microsoft.com/en-us/azure/container-apps/scale-app"}
  - {title: "Azure Linux Virtual Machines pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/"}
  - {title: "Dsv5 size series", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series"}
  - {title: "Plan to manage costs for virtual machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/cost-optimization-plan-to-manage-costs"}
  - {title: "States and billing status of Azure Virtual Machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
tree_path: "app-hosting/functions-and-container-apps"
aliases: ["Azure Functions", "Azure Container Apps", "Azure Functions hosting plans"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Azure Functions, Azure Container Apps, Azure Functions hosting plans

*Prices as of 2026-12-31; check the Azure pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What is charged while nothing runs

| Hosting | While nothing runs |
|---|---|
| Functions, Flex Consumption plan without always ready instances | No instance is billed |
| Functions, Flex Consumption plan with always ready instances | The provisioned memory of those instances is billed |
| Functions, Premium plan | At least one instance is always billed |
| Functions, Dedicated plan | The App Service plan is billed |
| Container Apps, scaled to zero replicas | No resource consumption charge |
| Container Apps, at a minimum of one or more replicas | Replicas are billed, at a reduced rate while they are idle |

- A storage account is created by default with each function app, and it is charged separately.
- Flex Consumption is the plan that Microsoft recommends for new serverless function apps.
- The older Consumption plan is legacy, and its Linux option retires on 30 September 2028.

## Functions prices and free amounts

East US, US dollars, pay-as-you-go, from Microsoft's price list.

| Meter | Price |
|---|---|
| Flex Consumption, on demand execution time | $0.000026 per GB-second |
| Flex Consumption, on demand executions | $0.40 per million |
| Flex Consumption, always ready baseline | $0.000004 per GB-second |
| Flex Consumption, always ready execution time | $0.000016 per GB-second |
| Premium plan, vCPU | $0.173 per vCPU-hour |
| Premium plan, memory | $0.0123 per GiB-hour |

- Each month, paid consumption subscriptions get the first 250,000 on demand executions and 100,000 GB-s free in Flex Consumption.
- Always ready billing has no free amounts.
- The legacy Consumption plan has its own free amounts of 1 million executions and 400,000 GB-s a month.
- Flex Consumption bills the memory of the instance while it executes, with a minimum of 1,000 ms for each execution period, then rounded up to the nearest 100 ms.
- The Premium plan has no execution charge.

## Container Apps prices and free amounts

East US, US dollars, Consumption plan.

| Meter | Active | Idle |
|---|---|---|
| vCPU, per second | $0.000024 | $0.000003 |
| Memory, per GiB-second | $0.000003 | $0.000003 |

- Requests from outside the environment cost $0.40 per million in East US, in US dollars.
- Each month, 180,000 vCPU-seconds, 360,000 GiB-seconds and 2 million requests per subscription are free.
- A replica is idle only when all conditions are met, such as using less than 0.01 vCPU cores and processing no request.
- When a revision runs more replicas than its minimum, all of its replicas are billed at the active rate.
- Container Apps jobs are billed at the active rate.
- Serverless GPU apps are always billed for active usage.
- An environment with one or more Dedicated workload profiles pays a management fee of $0.10 per hour in East US, in US dollars.
- Private endpoints and planned maintenance carry that management charge also in the Consumption plan.

## When a machine is cheaper

The example assumes a month of 730 hours, East US, US dollars, Linux, and leaves the free amounts out.

| Running all month | Price for the month |
|---|---|
| Container Apps, 1 vCPU and 2 GiB, always active | $78.84 |
| Container Apps, 1 vCPU and 2 GiB, always idle | $23.65 |
| Virtual machine Standard_D2s_v5 with 2 vCPUs and 8 GiB, $0.096 per hour | $70.08 |

A service that is busy all month can cost less on a machine. You then manage the machine yourself, and its disks are billed too.

## What an instance that waits costs

For the same month in East US, in US dollars, an instance that does no work still costs money in two plans.

| Instance kept ready for 730 hours | Price for the month |
|---|---|
| Flex Consumption, one always ready instance of 2,048 MB, baseline only | $21.02 |
| Premium plan, one EP1 instance with 1 vCPU and 3.5 GB | $157.72 |

## What to look at first

1. Find the Premium plans and check that each needs to stay warm.
2. Check which Flex Consumption apps have always ready instances.
3. Check the minimum replica count of each container app, because the default is 0.

## When not to do it

- Do not scale to zero when the first request must be answered without a startup delay.
- A container app without ingress, a custom scale rule or a minimum replica cannot start again after it scales to zero.
- Do not move steady work to a serverless meter without comparing it with a plan or a machine.

## Cost Coach

Cost Coach reads your Azure costs by service, resource group and region, and does not look inside your apps.

## Sources

- [Azure Functions scale and hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
- [Azure Functions Flex Consumption plan hosting](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)
- [Azure Functions Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan)
- [Azure Functions Dedicated hosting](https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan)
- [Azure Functions pricing](https://azure.microsoft.com/en-us/pricing/details/functions/)
- [Billing in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/billing)
- [Scaling in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)
- [Azure Linux Virtual Machines pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/)
- [Dsv5 size series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series)
- [Plan to manage costs for virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/cost-optimization-plan-to-manage-costs)
- [States and billing status of Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)

## See also

- [Azure Virtual Machines: Sizes, States and Schedules](../virtual-machines/azure-virtual-machines-sizes-and-states.md) (Azure Virtual Machines)
- [Azure: Choose Between Reservations, Savings Plans, Hybrid Benefit and Spot](../cross-service/azure-cross-service-commitment-discounts.md) (Azure Reservations)
