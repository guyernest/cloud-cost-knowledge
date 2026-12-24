---
type: "ServiceGuide"
title: "ECS, EKS, and Fargate Cost Optimization Best Practices"
description: "Helps cut ECS, EKS and Fargate spend with task right-sizing, Fargate Spot, Graviton, ECR endpoints and scheduled scaling."
status: "unverified"
tags: ["compute", "prices-as-of-2026-04-21"]
sources:
  - resource: "urn:cost-coach:knowledge:compute/containers"
tree_path: "compute/containers"
aliases: ["Amazon Elastic Container Service", "Amazon ECS", "ECS", "Amazon EKS", "EKS", "AWS Fargate", "Fargate"]
usage_types: ["Fargate-vCPU-Hours:perCPU", "Fargate-GB-Hours:perGB", "BoxUsage:EKS"]
related_patterns: ["right-sizing", "container-logging", "savings-plans"]
prices_as_of: "2026-04-21"
---
**Also known as:** Amazon Elastic Container Service, Amazon ECS, ECS, Amazon EKS, EKS, AWS Fargate, Fargate

**Cost Explorer usage types:** `Fargate-vCPU-Hours:perCPU`, `Fargate-GB-Hours:perGB`, `BoxUsage:EKS`

*Prices as of 2026-04-21; check the AWS pricing page.*

## Top Cost Drivers

1. **Over-provisioned task/pod definitions** — Fargate charges per reserved vCPU-hour ($0.04048) and per GB-hour ($0.004445). A task defined as 1 vCPU / 4 GB but using 0.25 vCPU / 1 GB wastes 75% of compute spend. ECS on EC2 over-provisions at both the task level and the underlying instance level.
2. **Always-on Fargate tasks for variable workloads** — Fargate On-Demand costs accumulate 24/7 even during low-traffic periods. Unlike Lambda, Fargate tasks do not scale to zero by default.
3. **EKS control plane** — The EKS control plane costs $0.10/hour ($73/month) per cluster. Multiple small clusters (dev, staging, QA) add up quickly.
4. **Container image pulls through NAT** — ECS/EKS clusters pulling images from ECR through a NAT Gateway pay $0.045/GB in NAT processing fees. A large image (1 GB) pulled across 50 tasks costs $2.25 per deployment in NAT fees alone.

## Quick Wins

1. **Use Fargate Spot for fault-tolerant workloads** — Saves up to 70% vs On-Demand Fargate. Appropriate for batch jobs, queue workers, and background processing. Set up a mixed capacity provider strategy with Spot as primary and On-Demand as fallback.
2. **Switch to Graviton (`arm64`) task definitions** — Graviton Fargate tasks cost ~20% less per vCPU-hour and per GB-hour than x86. Most containerized workloads (Go, Node, Python, Java) run unmodified on `arm64`. Set `--runtime-platform '{"cpuArchitecture":"ARM64","operatingSystemFamily":"LINUX"}'`.
3. **Right-size task CPU/memory** — Review ECS CloudWatch `CPUUtilization` and `MemoryUtilization` at the service level. Tasks averaging < 20% CPU are candidates for smaller definitions. Fargate supports fractional vCPU (0.25, 0.5) — not everything needs 1 full vCPU.
4. **Add ECR VPC Endpoint** — Eliminates NAT Gateway charges for image pulls. Cost: $0.01/hour + $0.01/GB (vs NAT's $0.045/GB). For clusters pulling images frequently, this saves 75% on image transfer costs.

## Optimization Strategies

1. **Scale ECS services to zero during off-hours** — For non-production services, use Application Auto Scaling scheduled actions to set `desired_count = 0` at night and back to N in the morning. Unlike EC2, Fargate tasks at desired=0 incur zero compute cost.

2. **Use ECS Service Connect or App Mesh for traffic-based scaling** — Scale based on actual request rate (requests-per-target from ALB) rather than CPU utilization. CPU-based scaling often lags behind traffic spikes and maintains too many tasks during valleys.

3. **Consolidate EKS clusters for non-production** — Run dev, staging, and QA workloads on a single EKS cluster using namespaces for isolation. This saves $146/month in control plane costs for every two clusters consolidated. Use ResourceQuotas for namespace-level resource limits.

4. **Use Karpenter instead of Cluster Autoscaler on EKS** — Karpenter provisions right-sized EC2 instances (including Spot) directly based on pending pod requirements. It eliminates the "instance type bin-packing" inefficiency of Cluster Autoscaler, which scales in fixed instance-group increments. Karpenter typically achieves 15-30% better node utilization.

5. **Cache container images with ECR pull-through cache** — For public images (Docker Hub, GitHub Container Registry), ECR pull-through cache stores a copy in your private ECR, reducing external data transfer and eliminating Docker Hub rate limits. First pull is external; subsequent pulls are regional ECR transfers.

## Monitoring Checklist

- Review Fargate task CPU/memory utilization in CloudWatch Container Insights. Tasks with < 20% average utilization across both dimensions are over-provisioned.
- Track `RunningTaskCount` per service over 24 hours. Services that never scale below their baseline may benefit from scheduled scaling or Spot capacity.
- Monitor EKS node utilization via `kubectl top nodes`. Nodes at < 40% CPU or memory indicate poor bin-packing.
- Check ECR image sizes — images > 500 MB significantly increase pull times and NAT costs. Use multi-stage builds and minimal base images (Alpine, distroless).

## See also

- [Container Log Cost Optimization](../cross-service/aws-cross-service-container-logging.md) (Container logging)
- [Right-Sizing: Cross-Service Compute Optimization](../cross-service/aws-cross-service-right-sizing.md) (Right-sizing)
- [AWS Savings Plans: Commit for Compute Discounts](../cross-service/aws-cross-service-savings-plans.md) (Savings Plans)
- [AWS Lambda Cost Optimization Best Practices](aws-compute-lambda.md) (AWS Lambda)
- [NAT Gateway Cost Optimization](../networking/aws-networking-nat-gateway.md) (NAT Gateway)
- [Amazon CloudWatch Cost Optimization Best Practices](../observability/aws-observability-cloudwatch.md) (Amazon CloudWatch)
