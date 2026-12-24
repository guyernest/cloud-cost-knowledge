---
type: "ServiceGuide"
title: "AWS Step Functions Cost Optimization Best Practices"
description: "Helps cut Step Functions costs by choosing between Express and Standard workflows and reducing state transitions."
status: "unverified"
tags: ["serverless", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:serverless/step-functions"
tree_path: "serverless/step-functions"
aliases: ["AWS Step Functions", "Step Functions"]
usage_types: ["StateTransition", "StepFunctions-Express"]
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** AWS Step Functions, Step Functions

**Cost Explorer usage types:** `StateTransition`, `StepFunctions-Express`

*Prices as of 2026-04-03; check the AWS pricing page.*

## Top Cost Drivers

1. **State transitions (Standard Workflows)** — Standard Workflows charge $0.025 per 1,000 state transitions. Every `Task`, `Pass`, `Wait`, `Choice`, and `Parallel` state counts as a transition. A 10-state workflow running 10,000 times/day costs $75/day ($2,250/month).
2. **Wrong workflow type** — Standard Workflows (exactly-once, durable) cost per state transition. Express Workflows (at-least-once, short-lived) cost per execution + duration. High-frequency, short-duration workflows on Standard can cost 15-20x more than on Express.
3. **Unnecessary state transitions** — `Pass` states used only for variable mapping, excessive `Choice` branches, and deeply nested `Parallel` states all add transitions that incur per-transition charges.

## Quick Wins

1. **Convert high-frequency workflows to Express** — A workflow called 1,000 times/day with 10 state transitions costs ~$7.50/day on Standard. The same on Express costs ~$0.03/day. If your workflow completes in < 5 minutes and calls idempotent APIs (Lambda, DynamoDB, SQS), Express is the right choice.
2. **Minimize state transitions in Standard Workflows** — Move lightweight branching logic (if/else, variable mapping) inside Lambda functions instead of using `Choice` and `Pass` states. Each eliminated state saves $0.025/1,000 executions.
3. **Use JSONata (not JSONPath) for data transformation** — Step Functions with JSONata can transform data inline without `Pass` states, reducing state transition count. Available since November 2024.

## When to Use Each Workflow Type

| Criterion | Standard | Express |
|-----------|----------|---------|
| Duration limit | Up to 1 year | Up to 5 minutes |
| Execution guarantee | Exactly-once | At-least-once |
| Pricing | $0.025/1K transitions | $1.00/1M executions + duration |
| State history | Full audit trail | CloudWatch Logs only |
| Best for | Long-running, non-idempotent | High-frequency, idempotent |

**Rule of thumb:** If your workflow runs > 100 times/day AND completes in < 5 minutes AND all steps are idempotent, use Express. Otherwise, use Standard.

## Optimization Strategies

1. **Nest Express Workflows inside Standard** — For long-running workflows that include high-frequency sub-processes, call an Express Workflow from a Standard Workflow `Task` state. The Express sub-workflow handles the burst of transitions cheaply while the outer Standard workflow maintains durability for the overall process.

2. **Use `Map` state in Inline mode for batch processing** — Inline `Map` with Express runs child iterations as part of the parent execution, avoiding per-execution overhead. For processing 1,000 items, this is significantly cheaper than 1,000 separate executions.

3. **Batch Lambda calls** — Instead of invoking Lambda once per item in a `Map` state (1,000 items = 1,000 Lambda invocations + 1,000 state transitions), batch items into chunks and process 100 items per Lambda invocation. Reduces both Lambda invocations and Step Functions transitions by 10x.

## Monitoring Checklist

- Track `ExecutionsSucceeded` and `StateMachineStateTransitions` in CloudWatch to understand per-workflow cost.
- Review the top 10 state machines by transition count monthly — these are your optimization targets.
- Check for workflows with > 20 state transitions — candidates for consolidation or Express conversion.

## See also

- [AWS Lambda Cost Optimization Best Practices](../compute/aws-compute-lambda.md) (AWS Lambda)
