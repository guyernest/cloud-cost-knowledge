---
type: "CrossServicePattern"
title: "Instance Scheduling: Stop Paying for Idle Non-Production Resources"
description: "Helps stop paying for idle non-production resources by stopping, pausing or scaling them down on a schedule."
status: "unverified"
tags: ["cross-service", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:_cross_service/instance-scheduling"
tree_path: "_cross_service/instance-scheduling"
aliases: ["Instance scheduling"]
usage_types: []
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** Instance scheduling

**Cost Explorer usage types:** none specific to this topic

*Prices as of 2026-04-03; check the AWS pricing page.*

Most AWS compute services cannot scale to zero in provisioned mode. Non-production workloads (dev, test, staging, QA) running 24/7 waste 60-70% of their compute budget on hours when no one is using them.

## Services That Support Scheduling

| Service | Stop/Start? | Scale-to-Zero? | Scheduling Method |
|---------|-------------|----------------|-------------------|
| EC2 | Yes (stop/start) | No | Instance Scheduler, EventBridge + Lambda |
| RDS | Yes (stop, max 7 days) | Aurora Serverless v2 only | Instance Scheduler, EventBridge + Lambda |
| Neptune | Yes (stop, max 7 days) | Neptune Serverless only | EventBridge + Lambda, SSM Maintenance Window |
| Redshift | Yes (pause/resume) | Redshift Serverless only | Scheduled pause in console |
| SageMaker Notebooks | Yes (stop/start) | No | Lifecycle configs, auto-stop |
| EMR | Terminate cluster | Yes (transient clusters) | Step Functions orchestration |
| ECS on EC2 | Scale ASG to 0 | Fargate: set desired=0 | Application Auto Scaling schedules |

## Cost Impact

A typical development environment running 10 hours/day, 5 days/week:
- **Active hours:** 50h/week (vs 168h/week always-on)
- **Savings:** ~70% of compute costs for that environment
- **Example:** A db.r6g.large Neptune instance at $0.26/hr saves ~$80/month

For teams with multiple dev/test environments, scheduling is often the single highest-impact optimization.

## Implementation Options

### AWS Instance Scheduler (recommended)
- Official AWS solution deployed via CloudFormation
- Supports EC2 and RDS (including Aurora)
- Define schedules with timezone awareness, holidays, and overrides
- Cross-account support for organizations

### EventBridge + Lambda (flexible)
- Custom Lambda function triggered on a cron schedule
- Supports any AWS service with stop/start APIs
- Example for Neptune: `neptune.stop_db_cluster()` at 6 PM, `neptune.start_db_cluster()` at 8 AM

### Application Auto Scaling Scheduled Actions
- For ECS services: scale desired count to 0 at night, back to N in morning
- For DynamoDB: reduce provisioned capacity to minimum during off-hours

## Best Practices

1. **Tag resources for scheduling** — Use a tag like `Schedule=business-hours` to identify which resources should be managed. Instance Scheduler uses tags natively.
2. **Handle the 7-day stop limit** — RDS and Neptune auto-restart after 7 days of being stopped. Your scheduler must re-stop them or they'll run over the weekend.
3. **Allow manual overrides** — Developers sometimes need to work late or on weekends. Provide a mechanism (Slack bot, simple web UI, CLI command) to temporarily extend the schedule.
4. **Don't schedule production** — This pattern is for non-production only. Production workloads should use auto-scaling, Serverless, or Reserved/Savings Plans instead.
5. **Account for startup time** — Neptune and RDS take 5-15 minutes to start. Schedule the start time before developers arrive, not at the exact start of business hours.

## See also

- [AWS Savings Plans: Commit for Compute Discounts](aws-cross-service-savings-plans.md) (Savings Plans)
- [Amazon Redshift Cost Optimization Best Practices](../analytics/aws-analytics-redshift.md) (Amazon Redshift)
- [ECS, EKS, and Fargate Cost Optimization Best Practices](../compute/aws-compute-containers.md) (Amazon Elastic Container Service)
- [Amazon DynamoDB Cost Optimization Best Practices](../databases/aws-databases-dynamodb.md) (Amazon DynamoDB)
