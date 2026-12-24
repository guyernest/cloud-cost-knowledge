---
type: "CrossServicePattern"
title: "Lambda Observability Cost Optimization"
description: "Cross-cutting pattern for Lambda + CloudWatch observability cost optimization"
status: "unverified"
tags: ["cross-service", "prices-as-of-2026-04-02"]
sources:
  - resource: "urn:cost-coach:knowledge:_cross_service/lambda-observability"
tree_path: "_cross_service/lambda-observability"
aliases: ["Lambda observability"]
usage_types: []
related_patterns: []
prices_as_of: "2026-04-02"
---
**Also known as:** Lambda observability

**Cost Explorer usage types:** none specific to this topic

*Prices as of 2026-04-02; check the AWS pricing page.*

## Problem

Lambda functions generate CloudWatch costs across multiple dimensions: log ingestion,
custom metrics, X-Ray traces, and alarms. For high-invocation functions, observability
costs can rival compute costs.

## Key Strategies

1. **Use EMF instead of PutMetricData** -- Embedded Metric Format publishes metrics
   through CloudWatch Logs at log ingestion rates ($0.50/GB) instead of API call
   rates ($0.01/1000 calls). See the CloudWatch Metrics guide for implementation.

2. **Set log group retention** -- Lambda auto-creates log groups with no retention.
   Create explicit log groups in IaC with 14-30 day retention. This is the single
   highest-impact action for Lambda observability costs.

3. **Reduce log verbosity in production** -- Use the `LOG_LEVEL` environment variable
   to set WARN or ERROR level. Debug-level logging on a function invoked 1M times/day
   can generate 10+ GB/day in logs ($5/day = $150/month).

4. **Sample X-Ray traces** -- X-Ray charges $0.000001 per trace recorded. At 1M
   invocations/month, tracing every request costs $1/month. For high-volume functions,
   set sampling rate to 5-10% for representative data at lower cost.

5. **Use Lambda Insights selectively** -- Lambda Insights adds a CloudWatch agent
   layer that publishes system-level metrics (CPU, memory, network). Enable only on
   functions where you need this data -- it adds ~$0.60/function/month in custom
   metric costs plus log ingestion.

6. **Consolidate alarms** -- Use Metric Math to create composite alarms instead of
   per-function alarms. A single alarm on `SUM(Errors)` across all functions costs
   $0.10/month vs $0.10/function/month for individual alarms.

## See also

- [AWS Lambda Cost Optimization Best Practices](../compute/aws-compute-lambda.md) (AWS Lambda)
- [Amazon CloudWatch Cost Optimization Best Practices](../observability/aws-observability-cloudwatch.md) (Amazon CloudWatch)
