---
type: "ServiceGuide"
title: "Amazon EFS Cost Optimization Best Practices"
description: "Helps cut EFS costs with lifecycle tiering, throughput mode changes, unused file system clean-up and One Zone storage."
status: "unverified"
tags: ["storage", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:storage/efs"
tree_path: "storage/efs"
aliases: ["Amazon Elastic File System", "Amazon EFS", "EFS"]
usage_types: ["EFS:StorageUsage", "EFS:IAStorageUsage", "EFS:ProvisionedTP"]
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** Amazon Elastic File System, Amazon EFS, EFS

**Cost Explorer usage types:** `EFS:StorageUsage`, `EFS:IAStorageUsage`, `EFS:ProvisionedTP`

*Prices as of 2026-04-03; check the AWS pricing page.*

## Top Cost Drivers

1. **Storage tier mismatch** — EFS Standard costs $0.30/GB/month. EFS Infrequent Access (IA) costs $0.025/GB/month — 92% cheaper. EFS Archive costs $0.008/GB/month. Without lifecycle policies, all data stays in Standard tier indefinitely.
2. **Provisioned Throughput** — Provisioned Throughput costs $6.00/MiB/s/month above the free baseline (50 MiB/s per TB of Standard storage). Over-provisioned throughput on low-usage file systems is a common source of EFS waste.
3. **Forgotten file systems** — EFS file systems with no mount targets or no recent I/O activity still incur storage charges. A 500 GB EFS volume left from a decommissioned project costs $150/month on Standard.

## Quick Wins

1. **Enable Intelligent Tiering lifecycle policies** — Set a 30-day lifecycle policy to move untouched files to IA. Enable Archive tiering (90 days) for files accessed very rarely. This is the single highest-impact EFS optimization. A 1 TB file system where 70% of data is inactive saves ~$185/month.
2. **Switch from Provisioned to Elastic Throughput** — Elastic Throughput charges per-request ($0.04/GB read, $0.06/GB write) with no baseline reservation fee. For workloads with bursty or low average throughput (< 50% of provisioned), Elastic is cheaper. Check CloudWatch `MeteredIOBytes` over 7 days to compare.
3. **Audit for unused EFS file systems** — Check CloudWatch `ClientConnections` metric. File systems with 0 connections for 30+ days are candidates for deletion or archival to S3.
4. **Use One Zone storage for non-critical data** — EFS One Zone costs 47% less than Standard (multi-AZ). Appropriate for dev/test environments, scratch data, and workloads that can tolerate AZ-level unavailability.

## Optimization Strategies

1. **Right-size Provisioned Throughput** — If using Provisioned mode, review CloudWatch `PermittedThroughput` vs `MeteredIOBytes` over 14 days. If actual throughput is < 50% of provisioned, reduce the provisioned value or switch to Elastic.

2. **Consolidate small file systems** — Each EFS file system incurs a minimum monthly charge. Multiple small file systems (e.g., one per microservice) may cost more than a single shared file system with directory-level access points for isolation.

3. **Consider S3 for large-scale data** — EFS Standard at $0.30/GB/month is 13x more expensive than S3 Standard at $0.023/GB/month. If your workload accesses files sequentially or in batch (not random access from multiple hosts), S3 with FSx for Lustre or S3 Mountpoint may be more cost-effective.

## Storage Tier Comparison

| Tier | Per GB/month | Access Pattern | Retrieval Cost |
|------|-------------|----------------|----------------|
| EFS Standard | $0.30 | Frequent, low-latency | None |
| EFS Infrequent Access | $0.025 | < 1 access/month | $0.01/GB read |
| EFS Archive | $0.008 | Rarely accessed | $0.03/GB read |
| EFS One Zone | $0.16 | Single-AZ workloads | None |
| EFS One Zone IA | $0.0133 | Single-AZ, infrequent | $0.01/GB read |

*A 1 TB file system: Standard = $300/month, IA = $25/month, Archive = $8/month. The savings from lifecycle policies are dramatic.*

## Monitoring Checklist

- Enable CloudWatch `StorageBytes` metric broken down by storage class (Standard, IA, Archive) to track lifecycle policy effectiveness.
- Monitor `PercentIOLimit` — sustained values > 80% indicate the file system is throughput-constrained and may need Provisioned Throughput or migration to a larger deployment.
- Set alarms on `ClientConnections = 0` for > 7 days to detect abandoned file systems.
- Review `BurstCreditBalance` — if credits are always full, the file system has very low throughput demand and Elastic mode would be cheaper.
