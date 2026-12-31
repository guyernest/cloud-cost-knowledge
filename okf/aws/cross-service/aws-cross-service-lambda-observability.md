---
type: "CrossServicePattern"
title: "Lambda Observability Cost Optimization"
description: "Cross-cutting pattern for Lambda + CloudWatch observability cost optimization"
status: "unverified"
tags: ["cross-service", "prices-as-of-2026-12-31"]
sources:
  - resource: "urn:cost-coach:knowledge:_cross_service/lambda-observability"
  - resource: "https://aws.amazon.com/cloudwatch/pricing/"
  - resource: "https://aws.amazon.com/xray/pricing/"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/us-east-1/index.csv"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSXRay/current/us-east-1/index.csv"
  - resource: "https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html"
  - resource: "https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-view.html"
tree_path: "_cross_service/lambda-observability"
aliases: ["Lambda observability"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Lambda observability

**Cost Explorer usage types:** none specific to this topic

*Prices as of 2026-12-31; check the AWS pricing page.*

## Problem

Lambda functions generate CloudWatch costs across multiple dimensions: log ingestion,
custom metrics, X-Ray traces, and alarms. For high-invocation functions, observability
costs can rival compute costs.

## Key Strategies

1. **Use EMF instead of PutMetricData** -- Embedded Metric Format publishes metrics
   through CloudWatch Logs at log ingestion rates ($0.50/GB) instead of API call
   rates ($0.01/1000 calls). The metrics themselves are charged as custom metrics either
   way. See the CloudWatch Metrics guide for implementation.

2. **Set log group retention** -- Lambda auto-creates log groups with no retention.
   Create explicit log groups in IaC with 14-30 day retention. This is the single
   highest-impact action for Lambda observability costs.

3. **Reduce log verbosity in production** -- Use the `LOG_LEVEL` environment variable
   to set WARN or ERROR level. Debug-level logging on a function invoked 1M times/day
   can generate 10+ GB/day in logs ($5/day = $150/month).

4. **Sample X-Ray traces** -- X-Ray charges $0.000005 per trace recorded, after 100,000
   free traces a month. At 1M invocations/month, tracing every request costs $4.50/month. For high-volume functions,
   set sampling rate to 5-10% for representative data at lower cost.

5. **Use Lambda Insights selectively** -- Lambda Insights adds a CloudWatch agent
   layer that publishes system-level metrics (CPU, memory, network). Enable only on
   functions where you need this data -- it adds about $2.40/function/month in custom
   metric costs (8 metrics of $0.30 each) plus log ingestion.

6. **Consolidate alarms** -- Alarm on Lambda's account-wide `Errors` metric instead of
   on each function. That one alarm costs $0.10/month vs $0.10/function/month for
   individual alarms. A metric math alarm is charged for each metric in it.

## See also

- [AWS Lambda Cost Optimization Best Practices](../compute/aws-compute-lambda.md) (AWS Lambda)
- [Amazon CloudWatch Cost Optimization Best Practices](../observability/aws-observability-cloudwatch.md) (Amazon CloudWatch)
