---
type: "ServiceGuide"
title: "Amazon Redshift Cost Optimization Best Practices"
description: "Helps cut Redshift spend by pausing clusters, moving cold data to S3 and weighing Redshift Serverless."
status: "unverified"
tags: ["analytics", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:analytics/redshift"
tree_path: "analytics/redshift"
aliases: ["Amazon Redshift", "Redshift"]
usage_types: ["NodeUsage", "RedshiftStorage", "ServerlessComputeSeconds"]
related_patterns: ["instance-scheduling"]
prices_as_of: "2026-04-03"
---
**Also known as:** Amazon Redshift, Redshift

**Cost Explorer usage types:** `NodeUsage`, `RedshiftStorage`, `ServerlessComputeSeconds`

*Prices as of 2026-04-03; check the AWS pricing page.*

## Top Cost Drivers

1. **Always-on provisioned clusters** — Redshift provisioned clusters charge per node-hour whether queries are running or not. A `ra3.xlplus` cluster with 2 nodes costs approximately $1.086/hour ($790/month) running 24/7.
2. **Over-provisioned node count** — Clusters sized for peak load that runs a few hours per day waste compute the rest of the time. Unlike Redshift Serverless, provisioned clusters do not scale down automatically.
3. **Managed storage for cold data** — RA3 nodes decouple compute from storage, but managed storage still costs $0.024/GB/month. Large datasets with rarely-queried historical data inflate storage costs.

## Quick Wins

1. **Pause provisioned clusters during non-business hours** — Use `PauseCluster`/`ResumeCluster` API via EventBridge Scheduler. When paused, on-demand compute billing stops (storage continues). Running 12 hours/day instead of 24 saves 50% of compute cost.
2. **Move cold data to S3 and query via Redshift Spectrum** — Spectrum charges $5/TB scanned (same as Athena) instead of paying node-hours to store and query rarely-accessed data. Move data older than 90 days to S3 in Parquet format.
3. **Evaluate Redshift Serverless for intermittent use** — Serverless bills per RPU-second when active and costs nothing when idle. Break-even vs provisioned is roughly 36% active time per day (~8.5 hours). If your team runs analytics less than that, Serverless is cheaper.

## Optimization Strategies

1. **Migrate from DC2 to RA3** — AWS deprecated DC2 in April 2025. RA3 decouples compute from storage, so you pay $0.024/GB/month for managed storage separately instead of overpaying for compute-attached SSDs you may not need. For datasets > 1 TB where only a subset is frequently queried, RA3 typically costs less.

2. **Use Concurrency Scaling for bursty workloads** — Instead of sizing the cluster for peak concurrent queries, enable Concurrency Scaling to add temporary capacity during demand spikes. The first 1 hour/day of Concurrency Scaling is free. Beyond that, it costs the same per-second rate as your main cluster, but only when active.

3. **Use materialized views for repeated dashboard queries** — Dashboard queries that run the same aggregation hourly should use materialized views with `AUTO REFRESH`. This pre-computes the result and serves subsequent queries without re-scanning the base tables.

4. **Optimize sort keys and distribution styles** — Poorly distributed tables cause data skew, where some nodes do disproportionate work while others idle. Review `svv_table_info` for distribution skew. Use `KEY` distribution for join columns and `EVEN` distribution for large fact tables.

## Monitoring Checklist

- Monitor `PercentageDiskSpaceUsed` — if consistently < 50% on RA3, you may have more nodes than needed.
- Check `QueryRuntimeBreakdown` for scan-heavy queries that could benefit from sort keys or materialized views.
- Track Concurrency Scaling usage in the Redshift console to ensure free-tier credits are being utilized.
- Review Serverless workgroup `ComputeSeconds` to verify RPU usage matches expectations.

## See also

- [Instance Scheduling: Stop Paying for Idle Non-Production Resources](../cross-service/aws-cross-service-instance-scheduling.md) (Instance scheduling)
- [Amazon Athena Cost Optimization Best Practices](aws-analytics-athena.md) (Amazon Athena)
