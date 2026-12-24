---
type: "ServiceGuide"
title: "AWS Lambda Cost Optimization Best Practices"
description: "Best practices for optimizing AWS Lambda costs"
status: "unverified"
tags: ["compute", "prices-as-of-2026-04-21"]
sources:
  - resource: "urn:cost-coach:knowledge:compute/lambda"
tree_path: "compute/lambda"
aliases: ["AWS Lambda", "Lambda"]
usage_types: ["Lambda-GB-Second", "Lambda-Provisioned-GB-Second", "Request"]
related_patterns: ["lambda-observability", "savings-plans"]
prices_as_of: "2026-04-21"
---
**Also known as:** AWS Lambda, Lambda

**Cost Explorer usage types:** `Lambda-GB-Second`, `Lambda-Provisioned-GB-Second`, `Request`

## Top Cost Drivers

1. **Duration (GB-seconds)** — Lambda charges $0.0000166667 per GB-second. A function with 1 GB memory running for 500 ms costs 0.5 GB-seconds per invocation. At 10 million invocations/month with 500 ms average duration, this is $83.33/month (after the free tier). Duration is the primary cost lever — reduce it by optimizing code and right-sizing memory.
2. **Invocation count** — Lambda charges $0.20 per million requests (after the first 1 million free). High-frequency functions (triggered by SQS, Kinesis, or DynamoDB Streams) can generate tens of millions of invocations/month.
3. **Provisioned Concurrency** — Provisioned Concurrency keeps Lambda instances pre-initialized and charges continuously whether or not the function is invoked: $0.0000041667 per GB-second of provisioned capacity. A function with 1 GB memory and 10 provisioned concurrency instances costs approximately $90/month just for the provisioning, even at zero traffic.
4. **Ephemeral storage above 512 MB** — Lambda provides 512 MB of /tmp storage for free. Additional storage costs $0.0000000309 per GB-second. At 1 GB total storage, the additional 0.5 GB costs approximately $0.036 per million invocations (low impact unless invocations are extremely high).
5. **Cross-AZ data transfer** — If your Lambda function calls services (RDS, ElastiCache, MSK) in a different AZ, inter-AZ data transfer charges accumulate at $0.01/GB each way. Ensure Lambda functions and their downstream dependencies are in the same AZ where possible.

*Prices as of 2026-04-21; check the AWS pricing page.*

Prices vary by region.

## Quick Wins

1. **Right-size memory with AWS Compute Optimizer** — Enable Compute Optimizer for Lambda (free service). It analyzes invocation history and reports whether memory is over-provisioned. Many functions are configured with 512 MB or 1 GB when they use 128-256 MB in practice. Reducing memory from 1 GB to 256 MB saves 75% of duration costs.
2. **Switch to arm64 (Graviton) architecture** — Lambda arm64 (Graviton2) is approximately 20% cheaper per GB-second than x86_64 for the same code. If your runtime supports arm64 (Node.js, Python, Java, Go, Rust, .NET), change the architecture in the function configuration. No other changes are required for most interpreted runtimes; compiled binaries need recompilation.
3. **Audit and reduce Provisioned Concurrency** — List all functions with provisioned concurrency: `aws lambda list-provisioned-concurrency-configs --function-name <name>`. Provisioned Concurrency is only justified for functions with strict p99 latency SLAs (< 100 ms response time). Consider Application Auto Scaling to provision only during peak hours instead of 24/7.
4. **Batch SQS, Kinesis, and DynamoDB Streams events** — Instead of Lambda processing one event per invocation, increase the batch size (e.g., SQS batch size from 1 to 10). This reduces invocation count proportionally without significantly increasing duration per invocation.

## Optimization Strategies

1. **Use the Lambda Power Tuning tool** — The open-source AWS Lambda Power Tuning tool (SAR application) benchmarks your function at multiple memory configurations and plots the cost/performance trade-off. Run it on your highest-cost functions to find the optimal memory setting. A function configured at 512 MB may actually run faster at 1 GB (due to proportional CPU scaling) at lower total cost.

2. **Optimize cold starts to reduce billable duration** — Cold starts occur when Lambda initializes a new execution environment. Initialization time is billed. Reduce cold start time by: (1) minimizing deployment package size (remove unused dependencies), (2) moving expensive initializations outside the handler (connection pools, SDK clients — initialized once per container lifetime), and (3) using Lambda Snap Start for Java functions (eliminates most JVM startup time).

3. **Reduce invocation count with event filtering** — Lambda event source mappings (SQS, DynamoDB Streams, Kinesis) support filter patterns that discard events before invoking the function. Configure filters to only invoke Lambda when the event matches specific field values. This reduces invocations without changing application logic.

4. **Replace high-frequency Lambda polling with event-driven triggers** — Scheduled Lambda functions running every minute or second are expensive at scale. Replace polling patterns with event-driven triggers: S3 event notifications, DynamoDB Streams, EventBridge rules. Event-driven functions only run when there is work to do.

5. **Use Lambda@Edge and CloudFront Functions only when necessary** — Lambda@Edge charges per request and per GB of memory across all 13 AWS edge locations where it runs. For simple request/response transformations, CloudFront Functions (much cheaper — $0.10/million invocations) are usually sufficient. Reserve Lambda@Edge for complex logic that requires full Lambda capabilities.

6. **Monitor and optimize recursive invocation patterns** — Lambda functions that invoke other Lambda functions synchronously can compound costs rapidly. Use asynchronous invocations (event:invoke) or Step Functions for orchestration. Ensure recursive patterns have circuit breakers and maximum depth limits to prevent runaway cost.

## Monitoring Checklist

- Enable Compute Optimizer for Lambda and review memory utilization recommendations monthly. Target: actual memory use at 60-80% of allocated memory.
- Set CloudWatch alarms on `Throttles` metric per function. Throttling indicates under-provisioned concurrency reserves (not a cost issue, but a reliability one).
- Monitor `Duration` p50 and p99 per function. A high p99 vs p50 ratio indicates occasional expensive outliers (cold starts, slow downstream calls) — optimize these paths.
- Track Provisioned Concurrency costs monthly in Cost Explorer with usage type group-by. `Lambda-Provisioned-GB-Second` appears as a separate line item from `Lambda-GB-Second`.
- Review `ConcurrentExecutions` metric for each function. Functions frequently hitting the account concurrency limit (default: 1,000) cause throttling; functions rarely exceeding 10 concurrent executions have over-estimated reserved concurrency.
- Audit functions with `ReservedConcurrency = 0` (throttled) or very high reserved concurrency that is rarely used — both are cost or reliability risks.

## Cost Calculation Reference

| Item | Unit | Price |
|------|------|-------|
| Requests | per million | $0.20 (first 1M free/month) |
| Duration (x86_64) | per GB-second | $0.0000166667 |
| Duration (arm64) | per GB-second | $0.0000133334 (~20% cheaper) |
| Provisioned Concurrency (x86_64) | per GB-second | $0.0000041667 |
| Provisioned Concurrency (arm64) | per GB-second | $0.0000033334 |
| Ephemeral storage > 512 MB | per GB-second | $0.0000000309 |

*Free tier: 400,000 GB-seconds and 1 million requests per month. Verify at https://aws.amazon.com/lambda/pricing/*

## See also

- [Lambda Observability Cost Optimization](../cross-service/aws-cross-service-lambda-observability.md) (Lambda observability)
- [AWS Savings Plans: Commit for Compute Discounts](../cross-service/aws-cross-service-savings-plans.md) (Savings Plans)
- [Amazon CloudFront Cost Optimization Best Practices](../networking/aws-networking-cloudfront.md) (Amazon CloudFront)
- [AWS Step Functions Cost Optimization Best Practices](../serverless/aws-serverless-step-functions.md) (AWS Step Functions)
