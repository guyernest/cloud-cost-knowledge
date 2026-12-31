---
type: "ServiceGuide"
title: "Commitment Discounts: AWS and Azure Side by Side"
description: "Compares AWS Savings Plans with Azure reservations and the Azure savings plan: terms, payment, coverage, unused hours, returns and order."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["cross-provider", "aws", "azure", "commitments", "prices-as-of-2026-12-31"]
sources:
  - {title: "What are AWS Savings Plans", resource: "https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html"}
  - {title: "AWS Savings Plans types", resource: "https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html"}
  - {title: "How AWS Savings Plans apply", resource: "https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html"}
  - {title: "Returning a Savings Plan", resource: "https://docs.aws.amazon.com/savingsplans/latest/userguide/return-sp.html"}
  - {title: "AWS Savings Plans FAQs", resource: "https://aws.amazon.com/savingsplans/faqs/"}
  - {title: "What are Azure Reservations?", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations"}
  - {title: "How a reservation discount is applied", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/reservation-discount-application"}
  - {title: "Self-service exchanges and refunds for Azure Reservations", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/exchange-and-refund-azure-reservations"}
  - {title: "What are savings plans?", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/savings-plan-overview"}
  - {title: "How a savings plan discount is applied", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/discount-application"}
  - {title: "Buy a savings plan", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/buy-savings-plan"}
  - {title: "Decide between a savings plan and a reservation", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation"}
tree_path: "comparison/commitment-discounts"
aliases: ["Commitment discounts on AWS and Azure"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Commitment discounts on AWS and Azure

*Prices as of 2026-12-31; check the linked providers' pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

A commitment discount lowers the price of usage you promise for one year or three. What you do not use is still paid for, so the discount pays only on usage that stays.

## The four options

| Option | What you commit to | Terms, years | Largest discount the provider names | What it covers |
|---|---|---|---|---|
| AWS Compute Savings Plan | a spend per hour | 1 or 3 | up to 66% | EC2, Fargate and Lambda |
| AWS EC2 Instance Savings Plan | a spend per hour on one instance family in one region | 1 or 3 | up to 72% | EC2 in that family and region |
| Azure savings plan for compute | a spend per hour | 1 or 3 | up to 65% | listed Azure compute services |
| Azure reservation | one specific product | 1 or 3 | up to 72% | usage that matches what you bought |

- The percentages are maximums that each provider names, and your discount can be lower.
- The Azure savings plan list has Virtual Machines, App Service, Functions Premium, Container Instances, Dedicated Host, Container Apps and Spring Apps for Enterprise. It does not list Flex Consumption.
- Azure sells savings plans to organizations with an Enterprise Agreement, a Microsoft Customer Agreement or a Microsoft Partner Agreement.

## Payment, unused hours and leaving

| Option | Payment | Unused commitment | Return, refund or exchange |
|---|---|---|---|
| AWS Compute and EC2 Instance Savings Plans | all, partial or no upfront | lost, hour by hour | a short return window only |
| Azure savings plan | upfront or monthly | expires, hour by hour | no cancellation or refund |
| Azure reservation | upfront or monthly | lost, hour by hour | refunds within a limit, exchanges in some cases |

- AWS lets you return a Savings Plan for seven days after purchase, within the same calendar month, if its commitment is $100 per hour or less and you are under the return limit.
- Otherwise the terms of an AWS Savings Plan can't be changed after purchase.
- Azure reservation refunds are limited to 50,000 USD of canceled commitment in a 12-month rolling window.
- Reservations bought from February 1, 2027 can't be exchanged when savings plans support the service.

## In which order the discounts apply

- On AWS, Savings Plans apply after EC2 Reserved Instances.
- On AWS, EC2 Instance Savings Plans apply before Compute Savings Plans.
- On AWS, a Savings Plan goes to the usage with the highest savings percentage first.
- On Azure, reservations apply before savings plans.
- On Azure, a savings plan also starts with the usage that gets the highest discount.

## What to do first

1. Remove unused and oversized resources, on both clouds. A discount lowers rates, not waste.
2. Then commit only to the hourly floor that you expect to keep for the whole term.
3. Then choose the more specific option only for usage that will not change its size, family or region.

## A calculated example

The example assumes a commitment of $1.00 per hour for one year of 8,760 hours.

- You pay $8,760 over the year, whether or not you use it.
- In an hour where your eligible usage at plan prices comes to $0.60, the other $0.40 is lost.

## When not to commit

- Do not commit for a workload that you expect to stop or move within the term.
- Do not buy before you have removed what is idle.

## Cost Coach

Cost Coach reads your spend on both clouds, and its savings advice covers AWS only.

## Sources

- [What are AWS Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)
- [AWS Savings Plans types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html)
- [How AWS Savings Plans apply](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html)
- [Returning a Savings Plan](https://docs.aws.amazon.com/savingsplans/latest/userguide/return-sp.html)
- [AWS Savings Plans FAQs](https://aws.amazon.com/savingsplans/faqs/)
- [What are Azure Reservations?](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)
- [How a reservation discount is applied](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/reservation-discount-application)
- [Self-service exchanges and refunds for Azure Reservations](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/exchange-and-refund-azure-reservations)
- [What are savings plans?](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/savings-plan-overview)
- [How a savings plan discount is applied](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/discount-application)
- [Buy a savings plan](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/buy-savings-plan)
- [Decide between a savings plan and a reservation](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation)

## See also

- [Functions and Containers: AWS and Azure Side by Side](cross-provider-comparison-functions-and-containers.md) (Functions and containers on AWS and Azure)
- [Azure: Choose Between Reservations, Savings Plans, Hybrid Benefit and Spot](../azure/cross-service/azure-cross-service-commitment-discounts.md) (Azure Reservations)
- [AWS Savings Plans: Commit for Compute Discounts](../aws/cross-service/aws-cross-service-savings-plans.md) (Savings Plans)
