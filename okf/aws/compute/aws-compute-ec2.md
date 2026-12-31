---
type: "ServiceGuide"
title: "Amazon EC2 Cost Optimization Best Practices"
description: "Best practices for optimizing Amazon EC2 costs including instances, EBS, and Elastic IPs"
status: "unverified"
tags: ["compute", "prices-as-of-2026-12-31"]
sources:
  - resource: "urn:cost-coach:knowledge:compute/ec2"
  - resource: "https://aws.amazon.com/ec2/pricing/on-demand/"
  - resource: "https://aws.amazon.com/vpc/pricing/"
  - resource: "https://aws.amazon.com/ebs/pricing/"
  - resource: "https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html"
  - resource: "https://aws.amazon.com/savingsplans/compute-pricing/"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/us-east-1/index.csv"
  - resource: "https://pricing.us-east-1.amazonaws.com/savingsPlan/v1.0/aws/AWSComputeSavingsPlan/current/region_index.json"
tree_path: "compute/ec2"
aliases: ["Amazon EC2", "Amazon Elastic Compute Cloud - Compute", "EC2"]
usage_types: ["BoxUsage", "ElasticIP:IdleAddress"]
related_patterns: ["right-sizing", "savings-plans"]
prices_as_of: "2026-12-31"
---
**Also known as:** Amazon EC2, Amazon Elastic Compute Cloud - Compute, EC2

**Cost Explorer usage types:** `BoxUsage`, `ElasticIP:IdleAddress`

**Shared with other services:** `EBS:VolumeUsage`

## Top Cost Drivers

1. **On-demand instance hours** — The default pricing model. Instances running 24/7 on-demand with no commitment are the most expensive option. In us-east-1, a `c5.xlarge` costs approximately $0.17/hour ($124/month), while a 1-year EC2 Instance Savings Plan paid all upfront reduces this to approximately $0.10/hour ($73/month).
2. **EBS volumes and snapshots** — EBS volumes persist independently of instances. Stopped instances still incur EBS storage charges. gp3 volumes cost $0.08/GB/month; io2 volumes cost $0.125/GB/month + $0.065 per provisioned IOPS/month for the first 32,000 IOPS, with no free IOPS. Snapshots cost $0.05/GB/month (incremental after the first).
3. **Data transfer** — Inter-AZ data transfer costs $0.01/GB each way. Internet-egress data transfer ranges from $0.05 to $0.09/GB depending on volume tier, after the first 100 GB a month, which is free. NAT Gateway adds $0.045/GB processed on top of EC2 data transfer.
4. **Elastic IP addresses** — Every public IPv4 address costs $0.005/hour ($3.60/month each), an Elastic IP too, whether it is attached to a running instance or idle. Unused EIPs from terminated instances accumulate silently.
5. **Dedicated Hosts / Dedicated Instances** — Single-tenant hardware significantly increases costs and should only be used when required for compliance (e.g., BYOL licensing, regulatory isolation).

*Prices as of 2026-12-31; check the AWS pricing page.*

Prices vary by region and instance family.

## Quick Wins

1. **Terminate stopped instances with orphaned EBS volumes** — Use Cost Explorer to find EC2 stopped instance charges. For each stopped instance, evaluate whether it can be terminated. AMI the instance first if the disk state may be needed. Savings: eliminates EBS volume costs for unused instances.
2. **Delete orphaned EBS snapshots** — Run `aws ec2 describe-snapshots --owner-ids self` and audit snapshots older than 90 days with no associated AMI or instance. Remove unused snapshots to eliminate per-GB snapshot costs.
3. **Release unused Elastic IPs** — Run `aws ec2 describe-addresses --query 'Addresses[?AssociationId==null]'` to find unattached EIPs. Release them immediately. Each unattached EIP costs $3.60/month.
4. **Switch gp2 volumes to gp3** — gp3 is 20% cheaper per GB than gp2 and includes 3,000 IOPS and 125 MiB/s. gp2 performance depends on the volume size (3 IOPS per GiB up to 16,000, and 128 to 250 MiB/s), so a gp2 volume that uses more than gp3 includes needs extra IOPS or throughput on gp3, at an extra charge. Migration is a live operation with no downtime required.

## Optimization Strategies

1. **Use Compute Savings Plans for flexible coverage** — Compute Savings Plans apply to any EC2 instance family, region, OS, and tenancy, as well as AWS Fargate and Lambda. AWS states savings of up to 66% over on-demand. The discount you get depends on the instance type, region, operating system, term (1 or 3 years) and payment option. One example, a Linux `c5.xlarge` with shared tenancy in us-east-1, no upfront payment: $0.123/hour for 1 year (about 28% below the on-demand $0.17) and $0.082/hour for 3 years (about 52% below). Unlike EC2 Instance Savings Plans, Compute Savings Plans automatically apply as you change instance types.

2. **EC2 Savings Plans vs. Reserved Instances** — If your workload uses a specific instance family in a fixed region, EC2 Instance Savings Plans offer lower prices than Compute Savings Plans: AWS states savings of up to 72%, against up to 66%. For the `c5.xlarge` above, 1 year with no upfront payment, the rate is $0.107/hour instead of $0.123. Reserved Instances also offer high savings but are less flexible. Use the AWS Cost Explorer Savings Plans recommendations tool to find the optimal commitment level.

3. **Spot Instances for stateless and batch workloads** — Spot Instances offer up to 90% discount over on-demand pricing. They are suitable for fault-tolerant, stateless, or interruptible workloads: CI/CD build agents, batch processing, EMR clusters, and development/test environments. Use Spot with Auto Scaling groups and Spot Fleet with `capacity-optimized` allocation strategy to minimize interruptions.

4. **Migrate to Graviton (arm64)** — AWS Graviton3-based instances (c7g, m7g, r7g) are approximately 20% cheaper than equivalent x86 instances (c6i, m6i, r6i) for the same vCPU and memory. Many workloads can be migrated without code changes (compiled languages may need recompilation; container images need arm64 builds).

5. **Right-size using AWS Compute Optimizer** — Enable Compute Optimizer (free service) to get per-instance rightsizing recommendations based on 14 days of CloudWatch metrics. Target utilization: 60-80% CPU average. Instances at < 10% average CPU are significantly oversized.

6. **Schedule dev/test instances** — Use AWS Instance Scheduler or EventBridge + Lambda to automatically stop development and test instances outside working hours (e.g., 8 AM to 6 PM weekdays only). A dev environment running 10 hours/day, 5 days/week runs 50 of 168 hours a week, about 30% of a 24/7 schedule.

## Monitoring Checklist

- Enable AWS Compute Optimizer and review recommendations monthly. Look for instances with "Over-provisioned" flags.
- Monitor average CPU utilization in CloudWatch for instances < 10% over 7 days — these are rightsizing candidates.
- Set a CloudWatch alarm on `EBSReadBytes` and `EBSWriteBytes` for io2/io1 volumes to verify provisioned IOPS are actually being used (idle provisioned IOPS are wasted spend).
- Review data transfer charges monthly in Cost Explorer with usage type group-by. Isolate `DataTransfer-Regional-Bytes` (inter-AZ) vs `DataTransfer-Out-Bytes` (internet) to identify optimization targets.
- Review `aws ec2 describe-volumes --filters Name=status,Values=available` monthly to find unattached EBS volumes. Available (unattached) volumes incur storage charges with no value.
- Check Savings Plans utilization in the Cost Explorer Savings Plans console. Plans with < 80% utilization are over-committed; increase usage or sell unused RIs in the Marketplace.

## Cost Calculation Reference

| Item | Unit | Approximate Price (us-east-1) |
|------|------|-------------------------------|
| c5.xlarge on-demand | per hour | ~$0.17 |
| c5.xlarge 1-yr EC2 Instance Savings Plan, all upfront | per hour | ~$0.10 |
| gp3 EBS storage | per GB/month | $0.08 |
| io2 EBS storage | per GB/month | $0.125 |
| EBS snapshot | per GB/month | $0.05 |
| Elastic IP (attached or idle) | per hour | $0.005 |
| Inter-AZ data transfer | per GB (each way) | $0.01 |
| Internet egress (first 10 TB) | per GB | $0.09 |

Prices vary by region and instance family. Verify at https://aws.amazon.com/ec2/pricing/

## See also

- [Right-Sizing: Cross-Service Compute Optimization](../cross-service/aws-cross-service-right-sizing.md) (Right-sizing)
- [AWS Savings Plans: Commit for Compute Discounts](../cross-service/aws-cross-service-savings-plans.md) (Savings Plans)
- [NAT Gateway Cost Optimization](../networking/aws-networking-nat-gateway.md) (NAT Gateway)
