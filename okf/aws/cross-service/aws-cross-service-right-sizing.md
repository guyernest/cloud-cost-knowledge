---
type: "CrossServicePattern"
title: "Right-Sizing: Cross-Service Compute Optimization"
description: "Helps match EC2, Lambda, ECS, Fargate, EKS and database capacity to what the workload actually uses."
status: "unverified"
tags: ["cross-service", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:_cross_service/right-sizing"
tree_path: "_cross_service/right-sizing"
aliases: ["Right-sizing"]
usage_types: []
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** Right-sizing

**Cost Explorer usage types:** none specific to this topic

*Prices as of 2026-04-03; check the AWS pricing page.*

Right-sizing is the process of matching instance/resource capacity to actual workload requirements. It applies across all AWS compute services and is consistently the highest-impact cost optimization action.

## Services Where Right-Sizing Applies

### EC2 Instances
- Use AWS Compute Optimizer (free) for per-instance recommendations based on 14-day CloudWatch metrics.
- Target 60-80% average CPU utilization. Instances below 10% average CPU are significantly oversized.
- Migrate from `c5.2xlarge` to `c5.xlarge` (halving cost) if peak CPU stays below 60% on the smaller instance.
- Consider Graviton (arm64) instances for an additional 20% price-performance improvement.

### Lambda Functions
- Review `Duration` and `MaxMemoryUsed` CloudWatch metrics per function.
- Lambda allocates CPU proportional to memory. A function configured at 1024 MB but using only 200 MB is paying 5x more CPU than needed.
- Use AWS Lambda Power Tuning (open-source tool) to find the optimal memory/cost balance. It runs your function at different memory settings and recommends the cheapest configuration.
- Functions running > 15 minutes at high memory may be cheaper on Fargate or EC2.

### ECS / Fargate Tasks
- Fargate charges per vCPU-hour ($0.04048) and per GB-hour ($0.004445). Over-provisioned task definitions waste both dimensions.
- Review ECS CloudWatch `CPUUtilization` and `MemoryUtilization` at the service level. Tasks averaging < 20% CPU are candidates for smaller task definitions.
- For ECS on EC2, right-size the underlying EC2 instances AND the task definitions. An m5.2xlarge running 2 small tasks wastes most of its capacity.
- Use ECS Service Connect or App Mesh metrics to understand per-task resource consumption in multi-container task definitions.

### EKS Pods
- Use Kubernetes Vertical Pod Autoscaler (VPA) in recommend mode to analyze pod resource requests vs actual usage.
- Over-requested pods (e.g., `requests.cpu: 2` but using 0.3 cores) prevent bin-packing and waste node capacity.
- Combine with Cluster Autoscaler or Karpenter to ensure right-sized nodes match actual pod requirements.

### RDS / Neptune / Aurora
- Use AWS Compute Optimizer for RDS rightsizing recommendations (supports RDS MySQL, PostgreSQL, MariaDB).
- Monitor `CPUUtilization` and `FreeableMemory`. Instances at < 10% CPU and > 80% free memory are oversized.
- Consider Aurora Serverless v2 or Neptune Serverless for variable workloads — they auto-scale and avoid idle instance costs.

## Right-Sizing Process

1. **Collect metrics** — Enable Compute Optimizer and collect 14+ days of CloudWatch data.
2. **Identify candidates** — Filter for instances/tasks/functions with < 30% average CPU utilization.
3. **Validate** — Check peak utilization (P99), not just average. Ensure the smaller size can handle peaks.
4. **Test** — For EC2/RDS, test the smaller instance type in staging before production. For Lambda, use Power Tuning.
5. **Apply** — Resize during maintenance windows. For EC2, use AWS Systems Manager automation. For Lambda, update the memory configuration.
6. **Monitor** — Watch for increased latency or throttling after resizing. Revert if performance degrades.

## Impact Estimation

Right-sizing typically saves 20-40% of compute costs. The most common pattern is a 2x overprovisioned instance (e.g., xlarge when large suffices), which represents a 50% reduction for that resource. Across an account with many instances, the aggregate savings compound.

## See also

- [ECS, EKS, and Fargate Cost Optimization Best Practices](../compute/aws-compute-containers.md) (Amazon Elastic Container Service)
- [AWS Lambda Cost Optimization Best Practices](../compute/aws-compute-lambda.md) (AWS Lambda)
- [Amazon Neptune Cost Optimization Best Practices](../databases/aws-databases-neptune.md) (Amazon Neptune)
- [Amazon RDS and Neptune Cost Optimization Best Practices](../databases/aws-databases-relational.md) (Amazon Relational Database Service)
