---
type: "CrossServicePattern"
title: "Container Log Cost Optimization"
description: "Cross-cutting pattern for container log cost optimization with CloudWatch"
status: "unverified"
tags: ["cross-service", "prices-as-of-2026-12-31"]
sources:
  - resource: "urn:cost-coach:knowledge:_cross_service/container-logging"
  - resource: "https://docs.aws.amazon.com/eks/latest/best-practices/cost-opt-observability.html"
  - resource: "https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/S3Export.html"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/us-east-1/index.csv"
tree_path: "_cross_service/container-logging"
aliases: ["Container logging"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Container logging

**Cost Explorer usage types:** none specific to this topic

*Prices as of 2026-12-31; check the AWS pricing page.*

## Problem

Container workloads (ECS, EKS, Fargate) generate high log volumes through the
`awslogs` driver. Without controls, log costs often exceed compute costs for
high-throughput services.

## Key Strategies

1. **Set retention policies on all container log groups** -- Default retention is
   indefinite. Set 14-30 days for application logs. For long-term retention,
   stream the logs to S3 with a subscription filter through Amazon Data Firehose; AWS
   describes this as more cost efficient than keeping them indefinitely in CloudWatch.

2. **Use CloudWatch Logs Insights sparingly** -- Insights charges $0.005/GB scanned.
   For repeated queries, create Metric Filters instead (free after custom metric
   charge). Reserve Insights for ad-hoc debugging.

3. **Filter logs at the source** -- Configure log level to WARN or ERROR in production.
   Use structured logging (JSON) to enable efficient Metric Filters without scanning
   full log content.

4. **Use Subscription Filters for streaming** -- Instead of pulling logs with Insights
   queries, push matching log events to Lambda or Kinesis via Subscription Filters.
   Filters run continuously at no additional charge beyond the destination costs.

5. **Create log groups explicitly in IaC** -- The `awslogs` driver auto-creates log
   groups without tags or retention. Define them in your IaC with tags and retention
   to prevent uncontrolled growth and untagged resources.

6. **Consider Fluent Bit for EKS** -- The AWS for Fluent Bit image can route logs
   directly to S3, bypassing CloudWatch entirely for non-critical logs. Use
   CloudWatch only for logs that need real-time alerting.

## See also

- [ECS, EKS, and Fargate Cost Optimization Best Practices](../compute/aws-compute-containers.md) (Amazon Elastic Container Service)
- [Amazon CloudWatch Cost Optimization Best Practices](../observability/aws-observability-cloudwatch.md) (Amazon CloudWatch)
