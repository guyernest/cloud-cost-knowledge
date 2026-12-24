---
type: "ServiceGuide"
title: "Amazon RDS and Neptune Cost Optimization Best Practices"
description: "Best practices for optimizing Amazon RDS, Aurora, and Neptune costs"
status: "unverified"
tags: ["databases", "prices-as-of-2026-04-02"]
sources:
  - resource: "urn:cost-coach:knowledge:databases/relational"
tree_path: "databases/relational"
aliases: ["Amazon Relational Database Service", "Amazon RDS", "RDS", "Amazon Aurora", "Aurora"]
usage_types: ["InstanceUsage", "StorageUsage", "BackupUsage", "Multi-AZUsage"]
related_patterns: []
prices_as_of: "2026-04-02"
---
**Also known as:** Amazon Relational Database Service, Amazon RDS, RDS, Amazon Aurora, Aurora

**Cost Explorer usage types:** `InstanceUsage`, `StorageUsage`, `BackupUsage`, `Multi-AZUsage`

## Top Cost Drivers

1. **Instance hours (db.r5 / db.r6g)** — RDS and Neptune are billed by the hour for running instances. Memory-optimized families (r5, r6g, r6i) are significantly more expensive than burstable (t3/t4g). A `db.r5.2xlarge` in us-east-1 costs approximately $0.96/hour on-demand.
2. **Multi-AZ replication** — Multi-AZ deployments cost roughly 2x the single-AZ price because a standby replica is maintained at all times. For non-production environments, Multi-AZ is rarely necessary.
3. **Storage (auto-scaling)** — Aurora storage costs $0.10/GB/month and auto-scales without a cap by default. Neptune storage costs $0.10/GB/month. Unexpectedly large imports or log accumulation can cause storage to grow significantly.
4. **Backup storage** — Automated backups are free up to the size of the database. Additional backup retention beyond the minimum can add up, especially for large databases with long retention windows.
5. **Data transfer** — Cross-AZ data transfer from RDS to application instances costs $0.01/GB each way. Applications making many small cross-AZ queries pay for every byte transferred.

*Prices as of 2026-04-02; check the AWS pricing page.*

Prices vary by region, engine, and instance type.

## Quick Wins

1. **Stop idle non-production instances** — RDS and Neptune instances can be stopped for up to 7 days (Aurora clusters can be paused). An idle dev/test instance running 24/7 on-demand is the easiest cost to eliminate. Use AWS Instance Scheduler or Lambda cron to stop instances outside business hours.
2. **Evaluate Multi-AZ for non-prod** — Disable Multi-AZ on development, staging, and QA environments unless they must match production exactly. Savings: approximately 50% of the instance cost for that environment.
3. **Check for oversized instances** — Review CPU and memory utilization in CloudWatch. An instance running at < 10% CPU average is a candidate for downsizing. Use AWS Compute Optimizer for rightsizing recommendations.
4. **Audit backup retention windows** — Long backup retention (e.g., 35 days) on large databases adds significant backup storage costs. Reduce retention to 7 days for non-production environments.

## Optimization Strategies

1. **Migrate to Graviton (db.r6g / db.r8g)** — AWS Graviton-based instances deliver approximately 20% better price-performance than equivalent x86 instances (db.r5 → db.r6g). RDS and Aurora support Graviton for MySQL, PostgreSQL, and MariaDB. Neptune supports Graviton with db.r6g. Migration requires a minor version upgrade and can be done with a blue-green deployment or read replica promotion.

2. **Use Reserved Instances for stable workloads** — For production databases running 24/7, 1-year Reserved Instances provide approximately 40% savings over on-demand. 3-year Reserved Instances save approximately 60%. Use Convertible Reserved Instances if you anticipate instance type changes. Ensure the instance is stable before committing.

3. **Neptune: use bulk loader for large imports** — The Neptune Bulk Loader (S3 + HTTP API) is significantly cheaper than loading data via Gremlin traversals for large datasets. Gremlin load generates many API requests and parser overhead; the bulk loader processes S3 files in parallel with minimal API cost.

4. **Evaluate Aurora Serverless v2 for variable workloads** — Aurora Serverless v2 scales from 0.5 to 128 ACUs and charges only for capacity in use. For workloads with unpredictable or highly variable traffic (e.g., scheduled jobs, batch processing, dev/test), Serverless v2 can significantly reduce idle costs compared to provisioned instances.

5. **Set a maximum storage size for Aurora** — Aurora auto-scaling has no upper limit by default. Set a storage limit using the `--max-allocated-storage` parameter to prevent unbounded growth from runaway imports or log tables.

6. **Use read replicas instead of Multi-AZ for read scaling** — If Multi-AZ is configured primarily to offload read traffic, a single-AZ read replica may be more cost-effective while providing the same read-scale benefit.

## Monitoring Checklist

- Set CloudWatch alarms on `CPUUtilization` and `FreeableMemory` for each RDS/Neptune instance. Sustained CPU < 10% or memory utilization < 30% indicates an oversized instance.
- Monitor `FreeStorageSpace` to detect unexpected storage growth. Alert when free storage falls below 20% of allocated storage.
- Track backup storage costs monthly in Cost Explorer, grouped by usage type. `RDS:BackupUsage` and `Aurora:BackupUsage` appear as separate line items.
- Set a CloudWatch budget alarm for combined RDS + Neptune spend to alert at 90% of expected monthly budget.
- For Neptune, monitor `GremlinRequestsPerSec` and `OpenCypherRequestsPerSec` CloudWatch metrics. High request rates with low CPU suggest many small queries — batch them for efficiency.
- Enable Performance Insights (free for db.t* instances; $0.02/vCPU/hour for larger) to identify slow queries that contribute to long-running and expensive instance hours.

## Cost Calculation Reference

| Item | Unit | Approximate Price (us-east-1) |
|------|------|-------------------------------|
| db.r6g.large (Single-AZ) | per hour | ~$0.23 |
| db.r6g.large (Multi-AZ) | per hour | ~$0.46 |
| Aurora storage | per GB/month | $0.10 |
| Backup storage (excess) | per GB/month | $0.021 |
| Neptune db.r6g.large | per hour | ~$0.26 |
| I/O (Aurora) | per million | $0.20 |
| Data transfer out | per GB | $0.09 (tiered) |

Multi-AZ roughly doubles the instance-hour cost. Verify current pricing at https://aws.amazon.com/rds/pricing/

## See also

- [Amazon Neptune Cost Optimization Best Practices](aws-databases-neptune.md) (Amazon Neptune)
