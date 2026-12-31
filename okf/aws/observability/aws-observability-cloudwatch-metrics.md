---
type: "ServiceGuide"
title: "CloudWatch Metrics: EMF vs PutMetricData"
description: "EMF vs PutMetricData guidance for cost-effective custom metrics"
status: "unverified"
tags: ["observability", "prices-as-of-2026-12-31"]
sources:
  - resource: "urn:cost-coach:knowledge:observability/cloudwatch/metrics"
  - resource: "https://aws.amazon.com/cloudwatch/pricing/"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/us-east-1/index.csv"
  - resource: "https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html"
  - resource: "https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html"
  - resource: "https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html"
tree_path: "observability/cloudwatch/metrics"
aliases: ["CloudWatch Metrics"]
usage_types: ["CW:GMD-Metrics", "CW:MetricMonitorUsage"]
related_patterns: ["lambda-observability"]
prices_as_of: "2026-12-31"
---
**Also known as:** CloudWatch Metrics

**Cost Explorer usage types:** `CW:GMD-Metrics`, `CW:MetricMonitorUsage`

*Prices as of 2026-12-31; check the AWS pricing page.*

## When to Use Embedded Metric Format (EMF)

Embedded Metric Format publishes custom CloudWatch metrics through CloudWatch Logs
instead of the PutMetricData API. It avoids the request charge of that API, which matters for
high-volume publishing. The metrics themselves cost the same as any custom metric.

**Cost comparison:**
- **PutMetricData API:** $0.01 per 1,000 API calls. A Lambda function invoked 1M
  times/month publishing 3 metrics per invocation = 3M API calls = $30/month.
- **EMF via CloudWatch Logs:** $0.50/GB log ingestion. The same 3M metric entries
  as structured log lines (~200 bytes each) = ~0.6 GB = $0.30/month, plus the custom
  metrics, charged as with PutMetricData.

**When EMF wins:** High-invocation Lambda functions, ECS containers emitting per-request
metrics, any workload publishing more than ~50,000 metrics/month.

**When PutMetricData wins:** Low-volume metric publishing (<1,000 calls/month) or metrics
from services without a log pipeline. Resolution is no reason to choose between them:
both publish high-resolution metrics, down to 1 second (in EMF, `"StorageResolution": 1`).

## How to Use EMF

### Lambda (Node.js)
```javascript
const { createMetricsLogger } = require('aws-embedded-metrics');

exports.handler = async (event) => {
  const metrics = createMetricsLogger();
  metrics.setNamespace('MyApp');
  metrics.putMetric('ProcessingTime', 42, 'Milliseconds');
  metrics.putMetric('ItemsProcessed', 10, 'Count');
  metrics.setDimensions({ Service: 'OrderProcessor' });
  await metrics.flush();
};
```

### Lambda (Python)
```python
from aws_embedded_metrics import metric_scope

@metric_scope
def handler(event, context, metrics):
    metrics.set_namespace("MyApp")
    metrics.put_metric("ProcessingTime", 42, "Milliseconds")
    metrics.set_dimensions({"Service": "OrderProcessor"})
```

### ECS / Fargate
Write JSON to stdout in EMF format. CloudWatch Logs agent picks it up automatically:
```json
{
  "_aws": {
    "Timestamp": 1234567890,
    "CloudWatchMetrics": [{
      "Namespace": "MyApp",
      "Dimensions": [["Service"]],
      "Metrics": [{"Name": "ProcessingTime", "Unit": "Milliseconds"}]
    }]
  },
  "Service": "OrderProcessor",
  "ProcessingTime": 42
}
```

## Key Guidelines

1. **Batch metrics in a single EMF log entry** -- Each EMF log line can contain up to
   100 metrics. Group related metrics together to minimize log volume.
2. **Watch dimension cardinality** -- Each unique dimension combination creates a
   separate CloudWatch metric ($0.30/metric/month after free tier). Avoid per-request
   or per-user dimensions.
3. **Set log retention** -- EMF metrics are extracted from logs, but the log data
   persists. Set 1-7 day retention on metric-only log groups to avoid storage costs.
4. **Use EMF for Lambda by default** -- It avoids the PutMetricData request charge; you
   pay log ingestion instead. An alarm with a period of 10 or 30 seconds needs a
   high-resolution metric, which EMF can publish too, and is charged at a higher rate.

## See also

- [Lambda Observability Cost Optimization](../cross-service/aws-cross-service-lambda-observability.md) (Lambda observability)
- [Amazon CloudWatch Cost Optimization Best Practices](aws-observability-cloudwatch.md) (Amazon CloudWatch)
