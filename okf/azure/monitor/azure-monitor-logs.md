---
type: "ServiceGuide"
title: "Azure Monitor Logs: Table Plans, Retention and the Daily Cap"
description: "Helps cut a log bill through table plans, filtering, retention and a daily cap, and shows what each one gives up."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["azure", "monitor", "prices-as-of-2026-12-31"]
sources:
  - {title: "Azure Monitor Logs cost calculations and options", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs"}
  - {title: "Azure Monitor Logs overview", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs"}
  - {title: "Query data in Basic and Auxiliary tables", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/logs/basic-logs-query"}
  - {title: "Configure a table plan", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-table-plans"}
  - {title: "Manage data retention in a Log Analytics workspace", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure"}
  - {title: "Set daily cap on a Log Analytics workspace", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/logs/daily-cap"}
  - {title: "Cost optimization and Azure Monitor", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/best-practices-cost"}
  - {title: "Transformations in Azure Monitor", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-transformations"}
  - {title: "Sampling in Application Insights", resource: "https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-sampling"}
  - {title: "Azure Monitor pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/monitor/"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
tree_path: "monitor/logs"
aliases: ["Azure Monitor", "Azure Monitor Logs", "Log Analytics workspace"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Azure Monitor, Azure Monitor Logs, Log Analytics workspace

*Prices as of 2026-12-31; check the Azure pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## Where the money goes

- Ingestion and retention are typically the largest charges of Azure Monitor.
- Each table has a plan, and one workspace can mix all three plans.

## The three table plans

East US, US dollars, pay-as-you-go, from Microsoft's price list.

| Table plan | Ingestion per GB | Interactive query | Retention included | Alerts |
|---|---|---|---|---|
| Analytics | $2.30 | Not charged by data scanned | 31 days | Yes |
| Basic | $0.50 | $0.005 per GB scanned | 30 days | Simple log alerts only, in preview |
| Auxiliary | $0.05 | $0.005 per GB scanned | 30 days | No |

- The first 5 GB of Analytics data per month and billing account are free.
- Some tables, such as `AzureActivity` and `Heartbeat`, have no ingestion charge.
- In a workspace with Microsoft Sentinel, Sentinel meters bill the ingestion of Basic and Auxiliary data.

## What Basic and Auxiliary cannot do

- Neither plan supports resource query scope or Insights.
- Basic tables can be queried for 30 days, and older data needs a search job unless the query includes an Auxiliary table.
- Queries of Auxiliary tables are unoptimized and can be slower.
- Not every Azure table supports these two plans.
- You can switch the plan of a table only once a week.

## What a month of logs costs

The example assumes 300 GB in a month in East US, priced in US dollars, all in one plan.

| Plan | Ingestion for the month |
|---|---|
| Analytics, after the free 5 GB | $678.50 |
| Basic | $150.00 |
| Auxiliary | $15.00 |

Scanning 1,000 GB of Basic data with queries adds $5.00 in East US, in US dollars.

## Retention

- Analytics retention can be extended to two years, at $0.10 per GB per month beyond the included days in East US, in US dollars.
- Long-term retention of up to 12 years costs $0.02 per GB per month in East US, in US dollars.
- A search job on long-term data costs $0.005 per GB scanned in East US, in US dollars, plus Analytics ingestion for its results.
- Setting Analytics retention below 31 days does not reduce cost.
- Application Insights data is retained for 90 days at no charge.
- Deleting data with the purge feature does not lower retention costs.

## The daily cap

- The cap stops the collection of billable data in Analytics and Basic tables for the rest of a 24-hour period.
- It does not only warn.
- Auxiliary tables are not subject to any daily cap.
- The cap cannot stop at the exact level, and data collected above it is still billed.
- Collection resumes at a reset hour that differs per workspace and cannot be configured.
- A banner appears in the portal and an event is written to the `Operation` table.
- While collection is stopped, you have no monitoring from that workspace, and alerts that depend on it are affected.
- Use the cap as a safeguard against spikes, not as routine cost control.

## Send less

1. In diagnostic settings, send only the log categories that you need.
2. Filter or reshape data with ingestion-time transformations.
3. Use sampling in Application Insights to send less telemetry.

For Auxiliary tables, a processing charge applies to all incoming data, also to what a transformation drops.

Microsoft's pricing page says that data filtered beyond 50% is billed for log processing, and that the start date of this billing will be announced.

## Commitment tiers

- Commitment tiers apply only to Analytics ingestion and start at 100 GB per day.
- The period of a commitment is 31 days.
- The 100 GB per day tier costs $196.00 per day in East US, in US dollars.
- Without the free 5 GB, it costs less than pay-as-you-go from 86 GB a day, and more at 85 GB a day.

## When not to do it

- Do not move a table to Basic or Auxiliary if an alert or a dashboard depends on features that the plan lacks.
- Do not commit to a tier until your daily volume is steady.

## Cost Coach

Cost Coach reads your Azure costs by service, resource group and region, and does not read your logs.

## Sources

- [Azure Monitor Logs cost calculations and options](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs)
- [Azure Monitor Logs overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs)
- [Query data in Basic and Auxiliary tables](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/basic-logs-query)
- [Configure a table plan](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-table-plans)
- [Manage data retention in a Log Analytics workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure)
- [Set daily cap on a Log Analytics workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/daily-cap)
- [Cost optimization and Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/best-practices-cost)
- [Transformations in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-transformations)
- [Sampling in Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-sampling)
- [Azure Monitor pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)
