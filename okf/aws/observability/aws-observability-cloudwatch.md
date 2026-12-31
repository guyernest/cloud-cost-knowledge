---
type: "ServiceGuide"
title: "Amazon CloudWatch Cost Optimization Best Practices"
description: "Best practices for optimizing Amazon CloudWatch costs"
status: "unverified"
tags: ["observability", "prices-as-of-2026-12-31"]
sources:
  - resource: "urn:cost-coach:knowledge:observability/cloudwatch"
  - resource: "https://aws.amazon.com/cloudwatch/pricing/"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/index.csv"
  - resource: "https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html"
  - resource: "https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions.html"
tree_path: "observability/cloudwatch"
aliases: ["Amazon CloudWatch", "AmazonCloudWatch", "CloudWatch", "CW"]
usage_types: ["CW:Requests"]
related_patterns: ["container-logging", "lambda-observability"]
prices_as_of: "2026-12-31"
---
**Also known as:** Amazon CloudWatch, AmazonCloudWatch, CloudWatch, CW

**Cost Explorer usage types:** `CW:Requests`

**Shared with other services:** `CW:GMD-Metrics`, `CW:MetricMonitorUsage`

## Top Cost Drivers

1. **VendedLog:DataScanned-Bytes** — Log Insights query data scanned charges ($0.005/GB scanned). A single expensive query scanning 1 TB costs $5. Repeated ad-hoc queries on large log groups compound quickly.
2. **VendedLog:Ingestion-Bytes** — Log ingestion costs $0.50/GB. Lambda, API Gateway, and VPC Flow Logs can generate gigabytes per day if retention and filters are not configured.
3. **CW:MetricMonitorUsage** — Custom metrics cost $0.30/metric/month for the first 10,000 metrics, and less above that. Only 10 are free. High-cardinality namespaces (e.g., one metric per user or request ID) generate thousands of metrics.
4. **CW:Alarms** — Standard alarms cost $0.10/alarm/month. High-resolution alarms cost $0.30/alarm/month. Zombie alarms accumulate silently.
5. **CW:Dashboard** — Each dashboard costs $3.00/month (first 3 are free). Many teams create per-service dashboards that are rarely viewed.
6. **ContainerInsights** — Container Insights is billed at standard CloudWatch custom metrics and log rates. A large EKS cluster with many pods can generate thousands of metrics per minute.

*Prices as of 2026-12-31; check the AWS pricing page.*

Prices may vary by region.

## Quick Wins

1. **Audit and delete unused dashboards** — List all dashboards with `aws cloudwatch list-dashboards`. Delete any that have not been opened in 30+ days. Savings: $3.00/month per dashboard removed.
2. **Set log retention on all log groups** — Log groups without a retention policy accumulate indefinitely. Set 30-day retention for most application logs; 90-day for audit/security logs. Check with: `aws logs describe-log-groups --query 'logGroups[?retentionInDays==null].logGroupName'`.
3. **Audit zombie alarms** — Find alarms in `INSUFFICIENT_DATA` state that are no longer connected to live metrics. These can be deleted without consequence. Check with: `aws cloudwatch describe-alarms --state-value INSUFFICIENT_DATA`.
4. **Evaluate Container Insights necessity** — If you do not use the Container Insights dashboards, disable enhanced monitoring. Standard CloudWatch metrics are often sufficient for basic health checks.

## Optimization Strategies

1. **Replace repeated Log Insights queries with metric filters** — If you run the same Log Insights query on a schedule to count errors or latency violations, create a CloudWatch Metric Filter instead. Metric filters are free (beyond the custom metric charge) and avoid per-query scan costs. Pair with a CloudWatch Alarm for alerting.

2. **Use Metric Math to consolidate GetMetricData calls** — Metric Math lets you compute derived metrics (sums, ratios) server-side without storing separate custom metrics. Instead of emitting `success_rate` as a separate metric, compute it from `success_count / total_count` using Metric Math in your dashboards and alarms.

3. **Export logs to S3 for long-term retention** — CloudWatch log storage costs $0.03/GB/month. S3 storage classes cost less per GB. A subscription filter forwards log events as they arrive, for example through Amazon Data Firehose to S3; it does not move logs that are already stored. The CloudWatch price page names no charge for the filter itself: the logs still pay ingestion into CloudWatch, and the destination charges its own price. Then set a short retention on the log group.

4. **Audit high-cardinality custom metric namespaces** — Run `aws cloudwatch list-metrics` and look for namespaces with hundreds or thousands of metrics per application. Common culprits: per-request, per-user, or per-session dimensions. Collapse dimensions or remove unused ones.

5. **Reduce Lambda log verbosity** — Lambda functions emit logs for every invocation by default. If a function is invoked millions of times per day, reduce log level to WARN or ERROR in production. Use `LOG_LEVEL` environment variable rather than hard-coded debug logging.

6. **Use embedded metric format (EMF) for Lambda metrics** — EMF writes metrics into CloudWatch Logs, without PutMetricData calls. You pay for log ingestion and storage, and the metrics it creates are charged as custom metrics. What you save is the request charge of PutMetricData, which matters for high-invocation functions.

## Monitoring Checklist

- Set a CloudWatch budget alarm on the `Amazon CloudWatch` service spend. Alert at 80% of expected monthly budget.
- Monitor `VendedLog:DataScanned-Bytes` usage per log group. Log groups with high scan volume are candidates for metric filter replacement.
- Track the total number of custom metrics in your account monthly. Set an alarm if the count exceeds your threshold (e.g., > 5,000 custom metrics).
- Review Container Insights costs monthly using Cost Explorer filtered to `Amazon CloudWatch` with `USAGE_TYPE` group-by to isolate `ContainerInsights` charges.
- Use `aws logs describe-log-groups --query 'sort_by(logGroups, &storedBytes)[-10:].[logGroupName,storedBytes]'` to find your top 10 log groups by stored bytes. These are the highest-impact targets for retention policy updates.
- Check for VPC Flow Logs log groups. VPC Flow Logs can generate large volumes if attached to high-traffic interfaces. Consider filtering to REJECT traffic only, or exporting to S3 directly.

## Cost Calculation Reference

| Item | Unit | Approximate Price |
|------|------|-------------------|
| Custom metrics | per metric/month | $0.30 (first 10,000; 10 are free) |
| Log ingestion | per GB | $0.50 |
| Log storage | per GB/month | $0.03 |
| Log Insights queries | per GB scanned | $0.005 |
| Dashboards | per dashboard/month | $3.00 (first 3 free) |
| Standard alarms | per alarm/month | $0.10 |
| High-resolution alarms | per alarm/month | $0.30 |
| Container Insights | standard metrics + log rates | varies |

*Prices are for us-east-1. Verify current pricing at https://aws.amazon.com/cloudwatch/pricing/*

## See also

- [Container Log Cost Optimization](../cross-service/aws-cross-service-container-logging.md) (Container logging)
- [Lambda Observability Cost Optimization](../cross-service/aws-cross-service-lambda-observability.md) (Lambda observability)
