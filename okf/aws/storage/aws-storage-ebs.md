---
type: "ServiceGuide"
title: "Amazon EBS Cost Optimization Best Practices"
description: "Helps cut EBS costs from volume type mismatches, orphaned volumes, over-provisioned IOPS and accumulating snapshots."
status: "unverified"
tags: ["storage", "prices-as-of-2026-12-31"]
sources:
  - resource: "urn:cost-coach:knowledge:storage/ebs"
  - resource: "https://aws.amazon.com/ebs/pricing/"
  - resource: "https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html"
  - resource: "https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/us-east-1/index.csv"
tree_path: "storage/ebs"
aliases: ["Amazon Elastic Block Store", "Amazon EBS", "EBS"]
usage_types: ["EBS:VolumeUsage", "EBS:VolumeUsage.gp3", "EBS:VolumeUsage.io2", "EBS:SnapshotUsage"]
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Amazon Elastic Block Store, Amazon EBS, EBS

**Cost Explorer usage types:** `EBS:VolumeUsage`, `EBS:VolumeUsage.gp3`, `EBS:VolumeUsage.io2`, `EBS:SnapshotUsage`

*Prices as of 2026-12-31; check the AWS pricing page.*

## Top Cost Drivers

1. **Volume type mismatch** — gp2 volumes cost 25% more per GB than gp3, and the two do not perform the same: gp3 includes 3,000 IOPS and 125 MiB/s at every size, while gp2 gets 3 IOPS per GiB (at least 100, at most 16,000) and 128 to 250 MiB/s, depending on the volume size. io1/io2 volumes at $0.125/GB/month + $0.065/provisioned IOPS/month are dramatically more expensive than gp3 — yet many workloads don't need provisioned IOPS.
2. **Orphaned volumes** — Volumes that remain after instance termination (`DeleteOnTermination: false`) incur storage charges indefinitely. These are invisible in EC2 console unless you check the Volumes panel.
3. **Over-provisioned io2 IOPS** — Each provisioned IOPS costs $0.065/month. A volume provisioned at 10,000 IOPS but consistently using 2,000 wastes $520/month in unused IOPS.
4. **Snapshot accumulation** — Snapshots cost $0.05/GB/month (incremental). Automated backup policies that never clean up old snapshots grow linearly. The first snapshot stores all data written to the volume, and each later one stores only the blocks that changed. For a full 500 GB volume with 10 GB of new changes a day, 30 daily snapshots hold about 790 GB, or $39.50/month.

## Quick Wins

1. **Migrate gp2 to gp3** — gp3 is 20% cheaper per GB ($0.08/GB/month vs $0.10/GB/month) and includes 3,000 IOPS and 125 MiB/s. gp2 performance depends on the size: 3 IOPS per GiB, with bursts to 3,000 IOPS below 1 TiB, and 128 to 250 MiB/s. A gp2 volume above 1,000 GiB has more than 3,000 baseline IOPS, and a gp2 volume can deliver more than 125 MiB/s: where the workload uses that, provision the extra IOPS or throughput on gp3, both at an extra charge. Migration is a live, no-downtime operation via `ModifyVolume`.
2. **Delete orphaned volumes** — Run `aws ec2 describe-volumes --filters Name=status,Values=available` to find unattached volumes. Each available volume incurs full storage charges with zero value. Review and delete or snapshot them.
3. **Review io2 IOPS provisioning** — Check CloudWatch `VolumeReadOps` and `VolumeWriteOps` over 14 days. If peak IOPS is < 50% of provisioned, reduce the provisioned IOPS. Consider switching to gp3 with provisioned IOPS (up to 80,000 IOPS; each IOPS above the included 3,000 costs $0.005/month, 13x cheaper than the $0.065 of io2 for its first 32,000 IOPS).
4. **Set snapshot lifecycle policies** — Use Amazon Data Lifecycle Manager (DLM) to automatically create and delete snapshots on a schedule. Set retention to 7 days for dev, 30 days for staging, and 90 days for production.

## Optimization Strategies

1. **Use gp3 with provisioned IOPS for mid-range workloads** — gp3 supports up to 80,000 IOPS (500 IOPS per GiB of volume size, so 80,000 needs a volume of 160 GiB or more; on Outposts the limit is 16,000). IOPS above the included 3,000 cost $0.005/provisioned IOPS/month. A 500 GB gp3 volume with 10,000 IOPS costs $40 (storage) + $35 (7,000 IOPS above free 3,000) = $75/month. The same on io2 costs $62.50 (storage) + $650 (IOPS) = $712.50/month — nearly 10x more.

2. **Archive infrequent snapshots to EBS Snapshots Archive** — Archive tier costs $0.0125/GB/month (75% cheaper than standard snapshots). Snapshots must be restored before use (24-72 hours). Appropriate for compliance snapshots retained > 90 days that are rarely accessed.

3. **Enable EBS-optimized instances** — Modern instance types (c5, m5, r5 and later) are EBS-optimized by default with dedicated bandwidth to EBS. Older instance types without EBS optimization share network bandwidth with EBS, leading to inconsistent I/O and potentially requiring larger volume types to compensate.

4. **Use `st1` or `sc1` for sequential throughput workloads** — Throughput-optimized HDD (`st1`, $0.045/GB/month) and Cold HDD (`sc1`, $0.015/GB/month) are dramatically cheaper for sequential access patterns like log processing, data warehousing, and streaming workloads. Not suitable for random I/O.

## Monitoring Checklist

- Review `aws ec2 describe-volumes --filters Name=status,Values=available` monthly for orphaned volumes.
- Monitor `VolumeQueueLength` — consistently > 1 indicates the volume type may be undersized. Consistently 0 with high provisioned IOPS indicates over-provisioning.
- Track snapshot count and total size per volume using `aws ec2 describe-snapshots --owner-ids self`.
- Check Cost Explorer for `EBS:VolumeUsage.gp2` — any remaining gp2 volumes are migration candidates.
