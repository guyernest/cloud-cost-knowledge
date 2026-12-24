---
type: "ServiceGuide"
title: "Amazon EMR Cost Optimization Best Practices"
description: "Helps cut EMR spend on idle or oversized clusters with auto-termination, Spot task nodes, managed scaling and EMR Serverless."
status: "unverified"
tags: ["analytics", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:analytics/emr"
tree_path: "analytics/emr"
aliases: ["Amazon EMR", "Elastic MapReduce", "EMR"]
usage_types: ["ElasticMapReduce-InstanceUsage", "ElasticMapReduce-EBSUsage"]
related_patterns: ["right-sizing"]
prices_as_of: "2026-04-03"
---
**Also known as:** Amazon EMR, Elastic MapReduce, EMR

**Cost Explorer usage types:** `ElasticMapReduce-InstanceUsage`, `ElasticMapReduce-EBSUsage`

*Prices as of 2026-04-03; check the AWS pricing page.*

## Top Cost Drivers

1. **Cluster idle time** — EMR clusters left running after jobs complete are the most common source of waste. A single forgotten r5.4xlarge cluster running overnight wastes $10-15.
2. **Over-provisioned clusters** — Fixed-size clusters provisioned for peak load waste capacity during lighter phases of a job (data loading, shuffling, writing).
3. **On-Demand pricing for all nodes** — Using On-Demand for task nodes (stateless workers) misses Spot savings of up to 90%.

## Quick Wins

1. **Enable auto-termination with idle timeout** — Set `--auto-termination-policy` with 30-60 minute idle timeout. Prevents clusters from running indefinitely after job completion.
2. **Use Spot Instances for task nodes** — Task nodes are stateless (no HDFS data). Spot saves up to 90%. Keep master and core nodes On-Demand to avoid data loss. Use instance fleets with `capacity-optimized` allocation.
3. **Enable EMR Managed Scaling** — Samples workload metrics every 60 seconds and adjusts cluster size within your min/max range. More precise than manual step-based scaling.
4. **Consider EMR Serverless for intermittent workloads** — Pay only for vCPU and memory consumed per-second during execution. Eliminates baseline cluster costs entirely for teams running Spark/Hive a few hours per day.

## Optimization Strategies

1. **Use transient clusters instead of persistent ones** — Launch a cluster, run the job, terminate. Pair with Step Functions for orchestration. This guarantees zero idle costs between runs.

2. **Migrate to Graviton instances** — EMR supports `m6g`, `c6g`, `r6g` (Graviton2) with ~20% better price-performance. Most Spark/Hive workloads run without modification on ARM.

3. **Optimize Spark configurations** — Set `spark.dynamicAllocation.enabled=true` to release idle executors. Use `spark.sql.adaptive.enabled=true` (AQE) for automatic query optimization. Right-size executor memory to avoid excessive GC overhead.

4. **Use S3 instead of HDFS for persistent data** — HDFS on EMR requires always-on core nodes. S3 with EMRFS provides durable storage at $0.023/GB/month without dedicated compute. Reserve HDFS for intermediate shuffle data only.

## See also

- [Right-Sizing: Cross-Service Compute Optimization](../cross-service/aws-cross-service-right-sizing.md) (Right-sizing)
