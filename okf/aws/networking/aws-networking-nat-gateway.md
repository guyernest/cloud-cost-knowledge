---
type: "ServiceGuide"
title: "NAT Gateway Cost Optimization"
description: "Helps cut NAT Gateway hourly and data processing charges with VPC endpoints, per-AZ routing and traffic audits."
status: "unverified"
tags: ["networking", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:networking/nat-gateway"
tree_path: "networking/nat-gateway"
aliases: ["NAT Gateway", "NatGateway"]
usage_types: ["NatGateway-Hours", "NatGateway-Bytes"]
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** NAT Gateway, NatGateway

**Cost Explorer usage types:** `NatGateway-Hours`, `NatGateway-Bytes`

*Prices as of 2026-04-03; check the AWS pricing page.*

## Top Cost Drivers

1. **Per-GB data processing charge** — NAT Gateway costs $0.045/GB processed, on top of standard data transfer rates. A workload pushing 10 TB/month through NAT pays $450/month in processing fees alone — often exceeding the compute cost of the workload generating the traffic.
2. **Hourly charge** — $0.045/hour per NAT Gateway ($32.40/month). Even idle NAT Gateways in unused VPCs incur this base cost.
3. **Cross-AZ routing** — Routing traffic through a NAT Gateway in a different AZ adds $0.01/GB inter-AZ data transfer on top of the NAT processing charge. This happens when a single NAT Gateway serves multiple AZs.

## Quick Wins

1. **Replace NAT with Gateway VPC Endpoints for S3 and DynamoDB** — Gateway VPC Endpoints are completely free (zero hourly charge, zero per-GB charge). They route S3 and DynamoDB traffic directly over the AWS backbone, bypassing NAT entirely. Takes 5 minutes to create. Often eliminates 30-60% of NAT traffic.
2. **Add Interface VPC Endpoints for high-traffic AWS services** — Interface Endpoints for ECR, CloudWatch Logs, SQS, SNS, and Secrets Manager cost $0.01/hour + $0.01/GB — far cheaper than NAT's $0.045/GB at volume. A Kubernetes cluster pulling container images through NAT pays 4.5x more per GB than through an ECR endpoint.
3. **Deploy one NAT Gateway per AZ** — Route tables should direct each AZ's traffic to a NAT Gateway in the same AZ. Cross-AZ NAT routing adds unnecessary inter-AZ transfer charges.
4. **Audit NAT traffic with VPC Flow Logs** — Enable Flow Logs on the NAT Gateway ENI, then identify the top destination IPs. Most teams discover 60-80% of NAT traffic is AWS service calls that can move to VPC Endpoints immediately.

## Optimization Strategies

1. **Inventory all AWS service traffic through NAT** — Common high-volume offenders: ECR image pulls (container clusters), CloudWatch Logs (every Lambda invocation), S3 data transfers (ETL jobs), STS (credential refreshing). Each of these has a VPC Endpoint alternative.

2. **Consider NAT instances for low-throughput use cases** — For dev/test VPCs with < 1 GB/day of internet traffic, a `t4g.nano` NAT instance (~$3/month) is cheaper than a NAT Gateway ($32.40/month). Trade-off: you manage the instance, patching, and HA yourself.

3. **Eliminate unnecessary internet access** — Workloads that only talk to AWS services (Lambda calling DynamoDB, ECS pulling from ECR) do not need NAT at all if VPC Endpoints are configured. Remove the NAT route for subnets that only access AWS services.

## Cost Calculation Reference

| Item | Unit | Price (us-east-1) |
|------|------|--------------------|
| NAT Gateway | per hour | $0.045 |
| NAT Gateway data processing | per GB | $0.045 |
| Gateway VPC Endpoint (S3/DDB) | per hour / per GB | FREE |
| Interface VPC Endpoint | per hour per AZ | $0.01 |
| Interface VPC Endpoint data | per GB | $0.01 |
| Cross-AZ data transfer | per GB each way | $0.01 |

*A workload processing 1 TB/month through NAT pays $45 in processing alone. The same traffic through a Gateway Endpoint costs $0.*
