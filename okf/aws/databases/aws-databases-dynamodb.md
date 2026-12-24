---
type: "ServiceGuide"
title: "Amazon DynamoDB Cost Optimization Best Practices"
description: "Helps choose a DynamoDB capacity mode and cut throughput, storage and replication costs with auto-scaling, TTL and Standard-IA."
status: "unverified"
tags: ["databases", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:databases/dynamodb"
tree_path: "databases/dynamodb"
aliases: ["Amazon DynamoDB", "DynamoDB"]
usage_types: ["WriteCapacityUnit-Hrs", "ReadCapacityUnit-Hrs", "PayPerRequest-Write", "PayPerRequest-Read"]
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** Amazon DynamoDB, DynamoDB

**Cost Explorer usage types:** `WriteCapacityUnit-Hrs`, `ReadCapacityUnit-Hrs`, `PayPerRequest-Write`, `PayPerRequest-Read`

**Shared with other services:** `TimedStorage-ByteHrs`

## Top Cost Drivers

1. **Capacity mode mismatch** — DynamoDB offers two pricing modes: On-Demand (pay-per-request) and Provisioned (reserved throughput). Choosing the wrong mode is the most common source of DynamoDB overspend. On-Demand costs approximately 6.5x more per request than provisioned capacity at steady state, but provisioned capacity that sits idle is pure waste.
2. **Write-heavy cost asymmetry** — Write operations cost 5x more than reads. A Write Capacity Unit (WCU) costs $0.00065/hour versus $0.00013/hour for a Read Capacity Unit (RCU). Write-heavy tables on provisioned mode with equal read/write provisioning are overspending on unused read capacity.
3. **Over-provisioned reserved capacity** — Tables left on provisioned mode with auto-scaling set to a high minimum or without auto-scaling at all pay for unused throughput 24/7. A table provisioned at 1,000 WCUs but using only 200 wastes 80% of write spend.
4. **Global Tables replication** — Global Tables replicate every write to all regions. Replication WCUs are charged at 50% more than regular WCUs. A table replicated to 3 regions pays for 3x writes at 1.5x cost each.
5. **Storage for cold data** — DynamoDB Standard storage costs $0.25/GB/month. Tables that accumulate historical or audit data without TTL grow unbounded. DynamoDB Standard-IA storage costs $0.10/GB/month with higher read/write costs — appropriate for infrequently accessed data.

*Prices are for us-east-1. Check https://aws.amazon.com/dynamodb/pricing/ for current rates.*

## Quick Wins

1. **Audit capacity mode per table** — Use `aws dynamodb describe-table` to check each table's billing mode. For tables with predictable, steady throughput (>= 4 requests/second sustained), provisioned mode with auto-scaling is cheaper. For sporadic or unpredictable workloads, on-demand is simpler and avoids throttling.
2. **Enable auto-scaling on provisioned tables** — Tables on provisioned mode without auto-scaling cannot adapt to load changes. Enable auto-scaling with target utilization of 70% to avoid both over-provisioning and throttling.
3. **Set TTL on transient data** — Enable Time-to-Live (TTL) on tables storing session data, cache entries, or event logs. TTL deletes are free — they do not consume WCUs. Without TTL, these tables grow indefinitely.
4. **Review read/write ratio** — Check CloudWatch `ConsumedReadCapacityUnits` vs `ConsumedWriteCapacityUnits`. If your table consumes 10x more reads than writes, but is provisioned equally, reduce write capacity (or let auto-scaling handle it).

## Capacity Mode Decision Framework

| Criterion | On-Demand | Provisioned |
|-----------|-----------|-------------|
| Traffic pattern | Sporadic, unpredictable spikes | Steady, predictable baseline |
| Requests/second | < 4 sustained average | >= 4 sustained average |
| Cost per write | ~$1.25 per million | ~$0.19 per million (at 70% util) |
| Cost per read | ~$0.25 per million | ~$0.038 per million (at 70% util) |
| Throttling risk | None (scales instantly) | Possible if auto-scaling lags |
| Best for | Dev/test, new tables, event-driven | Production with known load |

**Rule of thumb:** If your table consistently processes more than ~4 requests/second on average, provisioned mode with auto-scaling is cheaper. Below that threshold, on-demand avoids paying for idle capacity.

## Optimization Strategies

1. **Right-size provisioned capacity using CloudWatch metrics** — Review `ConsumedReadCapacityUnits` and `ConsumedWriteCapacityUnits` over 14 days. Set auto-scaling minimum to the P10 (10th percentile) and maximum to P99 of observed consumption. Target utilization: 70%.

2. **Use DynamoDB Standard-IA for cold tables** — Tables accessed less than once per day on average should use Standard-IA storage class ($0.10/GB/month vs $0.25/GB/month). Read and write costs are higher, so this only saves money for truly infrequent access. Evaluate per-table using `ConsumedReadCapacityUnits` average over 30 days.

3. **Batch writes and reads** — `BatchWriteItem` supports up to 25 items per request and `BatchGetItem` up to 100 items. Batching reduces per-request overhead and may allow lower provisioned capacity. Transaction writes cost 2x regular writes — avoid `TransactWriteItems` unless ACID guarantees are needed.

4. **Use Reserved Capacity for stable production tables** — DynamoDB Reserved Capacity provides up to 77% discount for 1-year or 3-year commitments on provisioned tables. Each reservation buys a fixed amount of WCUs and RCUs. Analyze 3+ months of `ConsumedCapacityUnits` to determine the stable baseline before committing.

5. **Optimize Global Tables replication** — If only some items need global availability, consider splitting into a global table (replicated, for user-facing data) and a regional table (non-replicated, for analytics/logs). This reduces replicated write costs.

6. **Compress large attribute values** — DynamoDB charges per item size for reads and writes. A 4 KB item consumes 1 WCU; a 1 KB compressed item consumes 1 WCU too, but you fit 4x more data before crossing the next billing threshold. Use gzip or Snappy for large string/binary attributes.

## Monitoring Checklist

- Set CloudWatch alarms on `ThrottledRequests` to detect under-provisioned tables.
- Monitor `ConsumedReadCapacityUnits` vs `ProvisionedReadCapacityUnits` (same for writes). If consumed is consistently < 30% of provisioned, the table is over-provisioned.
- Track `AccountProvisionedReadCapacityUtilization` and `AccountProvisionedWriteCapacityUtilization` for account-wide capacity efficiency.
- Review `TimeToLiveDeletedItemCount` to confirm TTL is active and cleaning up expired items.
- Check Cost Explorer grouped by DynamoDB usage type monthly. `CommittedThroughput` line items indicate Reserved Capacity — verify they align with actual consumption.

## Cost Calculation Reference

| Item | Unit | Approximate Price (us-east-1) |
|------|------|-------------------------------|
| On-Demand Write | per million | ~$1.25 |
| On-Demand Read | per million | ~$0.25 |
| Provisioned WCU | per hour | $0.00065 |
| Provisioned RCU | per hour | $0.00013 |
| Standard Storage | per GB/month | $0.25 |
| Standard-IA Storage | per GB/month | $0.10 |
| Global Table rWCU | per hour | $0.000975 (1.5x WCU) |
| Reserved Capacity (1yr) | per 100 WCU | ~$0.000128/hr (~80% off) |

*Prices as of 2026-04-03; check the AWS pricing page.*

Verify at https://aws.amazon.com/dynamodb/pricing/
