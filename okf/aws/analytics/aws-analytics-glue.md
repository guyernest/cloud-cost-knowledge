---
type: "ServiceGuide"
title: "AWS Glue Cost Optimization Best Practices"
description: "Helps lower AWS Glue DPU-hours with job bookmarks, Flex execution, right-sized DPU counts and auto scaling."
status: "unverified"
tags: ["analytics", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:analytics/glue"
tree_path: "analytics/glue"
aliases: ["AWS Glue", "Glue"]
usage_types: ["Glue-DPU-Hour"]
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** AWS Glue, Glue

**Cost Explorer usage types:** `Glue-DPU-Hour`

*Prices as of 2026-04-03; check the AWS pricing page.*

## Top Cost Drivers

1. **DPU-hours** — Glue charges $0.44/DPU-hour for standard execution. A 10-DPU job running for 2 hours costs $8.80. Jobs over-provisioned with DPUs or reprocessing unchanged data are the primary source of Glue overspend.
2. **Reprocessing unchanged data** — Without job bookmarks, scheduled ETL jobs re-read and re-process the entire source dataset on every run. For a daily job where only 5% of data changes, this wastes 95% of compute.
3. **Idle DPU time** — Spark jobs have startup overhead (~2-5 minutes) and wind-down time. Without auto-scaling, all provisioned DPUs run for the full duration even during these idle phases.

## Quick Wins

1. **Enable Job Bookmarks** — Bookmarks track which data has been processed. On the next run, Glue only processes new or changed files. For a daily ETL where 5% of data changes, this is a 20x DPU reduction per run. Enable via `--job-bookmark-option job-bookmark-enable` in job parameters.
2. **Use Flex execution for non-time-sensitive jobs** — Flex jobs run on spare capacity at ~34% lower cost ($0.29/DPU-hour vs $0.44/DPU-hour). Appropriate for overnight batch transformations, data compaction, and archival jobs. Trade-off: jobs may wait for capacity, adding 1-20 minutes of startup delay.
3. **Right-size DPU count after the first run** — Check CloudWatch `glue.ALL.jvm.heap.usage` and `glue.driver.ExecutorAllCPUTime`. If average CPU utilization across workers is below 50%, halve the DPU count. Many teams default to 10 DPUs for jobs that run efficiently on 2-3.
4. **Enable Auto Scaling (Glue 3.0+)** — Auto Scaling adds and removes workers dynamically based on workload, eliminating idle DPU time during startup and wind-down. Set appropriate min/max bounds based on observed peak DPU usage.

## Optimization Strategies

1. **Use Glue 4.0 runtime** — Glue 4.0 includes optimized Spark with faster startup, reduced shuffle overhead, and improved auto-scaling. Upgrading from Glue 2.0/3.0 typically reduces DPU-hours by 15-30% for the same workload with no code changes.

2. **Push down predicates and column projections** — When reading from sources like S3 (Parquet/ORC), ensure your DynamicFrame or DataFrame operations push filter and column selection down to the source read. This reduces the amount of data shuffled across DPUs, lowering both runtime and cost.

3. **Consolidate small files before processing** — Many small files (< 128 MB each) cause high S3 GET request overhead and poor Spark parallelism. Use Glue's `groupFiles` option or a compaction job to merge small files into 128-512 MB chunks before ETL processing.

4. **Use crawlers judiciously** — Glue Crawlers charge DPU-hours to catalog data. Running crawlers too frequently on large S3 prefixes wastes compute. For tables with predictable schemas, define the table manually in the Glue Data Catalog instead of running a crawler.

## Cost Calculation Reference

| Item | Unit | Approximate Price |
|------|------|-------------------|
| Standard DPU-hour | per DPU-hour | $0.44 |
| Flex DPU-hour | per DPU-hour | ~$0.29 |
| Glue Crawler | per DPU-hour | $0.44 |
| Glue Data Catalog storage | per million objects/month | $1.00 |
| Glue Data Catalog requests | per million requests | $1.00 |

*A 10-DPU job running 1 hour daily for 30 days costs $132/month standard or ~$87/month Flex.*
