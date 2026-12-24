---
type: "ServiceGuide"
title: "Amazon Neptune Cost Optimization Best Practices"
description: "Helps cut Neptune instance, replica, storage and I/O costs with scheduling, Neptune Serverless and Graviton."
status: "unverified"
tags: ["databases", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:databases/neptune"
tree_path: "databases/neptune"
aliases: ["Amazon Neptune", "Neptune"]
usage_types: ["ServerlessNCU"]
related_patterns: ["instance-scheduling"]
prices_as_of: "2026-04-03"
---
**Also known as:** Amazon Neptune, Neptune

**Cost Explorer usage types:** `ServerlessNCU`

**Shared with other services:** `InstanceUsage`, `StorageUsage`, `BackupUsage`

## Top Cost Drivers

1. **Always-on instances** — Neptune instances cannot scale to zero in provisioned mode. A `db.r6g.large` runs approximately $0.26/hour ($190/month) whether it processes queries or not. Unlike DynamoDB or Aurora Serverless, idle Neptune instances cost the same as busy ones.
2. **Multi-AZ replication** — Production Neptune clusters typically have a read replica in a second AZ for high availability. This doubles instance costs. Non-production environments rarely need this.
3. **Storage auto-growth** — Neptune storage grows automatically and never shrinks. Deleted vertices and edges free internal pages but do not reduce billed storage. Bulk-loaded data that is later cleaned up still incurs storage charges.
4. **I/O costs** — Neptune charges $0.20 per million I/O operations. Complex graph traversals (e.g., multi-hop Gremlin `repeat().out()` queries) generate significantly more I/Os than simple lookups.

## Quick Wins

1. **Schedule non-production clusters** — Neptune instances can be stopped for up to 7 days at a time. Use AWS Instance Scheduler, EventBridge + Lambda, or Systems Manager Maintenance Windows to stop dev/test clusters overnight and on weekends. A cluster running 10h/day × 5 days/week uses 30% of always-on costs.
2. **Remove idle read replicas in non-prod** — Each read replica costs the same as the primary instance. If a non-production cluster has a replica for HA but receives no read traffic, delete it.
3. **Use Neptune Serverless for variable workloads** — Neptune Serverless scales between 1.0 and 128 NCUs (Neptune Capacity Units) and charges per NCU-hour ($0.16/NCU-hour). For workloads with long idle periods or unpredictable spikes, Serverless can be significantly cheaper than a provisioned instance sitting idle.

## Optimization Strategies

1. **Implement instance scheduling for internal/dev workloads** — Neptune cannot scale to zero, but it can be stopped. Create an automated schedule to stop clusters outside business hours. For a db.r6g.large, running only during business hours (50h/week vs 168h/week) saves approximately $130/month per instance.

2. **Migrate to Graviton instances** — Neptune supports `db.r6g` (Graviton2) instances with approximately 20% better price-performance than `db.r5` (x86). Migration requires a minor engine version upgrade and a brief failover.

3. **Optimize traversal depth** — Each `repeat().out()` hop in Gremlin multiplies I/O operations. Set explicit depth limits (`.times(N)`) and use `fold()/unfold()` patterns to batch intermediate results. For OpenCypher, use `MATCH` patterns with bounded variable-length relationships instead of unbounded `*..` patterns.

4. **Clone instead of snapshot-restore for testing** — Neptune Fast Cloning creates a copy of a cluster in minutes using copy-on-write, sharing storage with the source. This is faster and cheaper than snapshot-restore for creating test environments, and the clone only incurs additional storage costs for modified data.

5. **Consider Aurora Serverless + pgvector for simple graph queries** — If your graph workload is primarily property lookups and 1-2 hop traversals (not deep graph analytics), PostgreSQL with `pgvector` or adjacency list tables in Aurora Serverless v2 may provide equivalent functionality at lower cost with scale-to-zero capability.

## Monitoring Checklist

- Set CloudWatch alarms on `CPUUtilization` < 10% averaged over 7 days to identify idle instances.
- Monitor `GremlinRequestsPerSec` and `OpenCypherRequestsPerSec` — if both are 0 for extended periods, the cluster is idle and should be scheduled or converted to Serverless.
- Track `VolumeBytesUsed` over time. If storage only grows and never decreases after bulk deletes, consider cloning to a new cluster to reclaim space.
- Review Neptune Serverless `NCUUtilization` to verify the cluster is actually scaling down during idle periods.

## Cost Calculation Reference

| Item | Unit | Approximate Price (us-east-1) |
|------|------|-------------------------------|
| db.r6g.large (provisioned) | per hour | ~$0.26 |
| db.r6g.xlarge (provisioned) | per hour | ~$0.52 |
| Neptune Serverless (NCU) | per NCU-hour | ~$0.16 |
| Storage | per GB/month | $0.10 |
| I/O operations | per million | $0.20 |
| Backup storage (excess) | per GB/month | $0.021 |

*Prices as of 2026-04-03; check the AWS pricing page.*

Verify at https://aws.amazon.com/neptune/pricing/

## See also

- [Instance Scheduling: Stop Paying for Idle Non-Production Resources](../cross-service/aws-cross-service-instance-scheduling.md) (Instance scheduling)
- [Amazon RDS and Neptune Cost Optimization Best Practices](aws-databases-relational.md) (Amazon Relational Database Service)
