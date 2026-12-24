---
type: "TaggingQuirk"
title: "ECS Tagging Quirks"
description: "ECS auto-created resources and IaC tagging patterns"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/ecs"
tree_path: "tagging/service-quirks/ecs"
aliases: ["ECS tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** ECS tagging

**Cost Explorer usage types:** none specific to this topic

## ECS (Elastic Container Service)

### Auto-Created Resources

- **CloudWatch Log Group** -- Created from the `awslogs` log driver in task definitions.
  The log group path follows the pattern `/ecs/{task-definition-family}`.
- **ENIs (Elastic Network Interfaces)** -- Created by Fargate for each task. These are
  ephemeral and cannot be pre-tagged.

### Tagging Quirks

- **ECS Services** -- Support tags. Use `propagateTags: SERVICE` to propagate to tasks.
- **Tasks** -- Support tags. Propagated from service or task definition.
- **Task Definitions** -- Support tags (registered at task definition level).

### Fix: Explicit Log Group for ECS

#### CDK (TypeScript)
```typescript
import { LogGroup, RetentionDays } from 'aws-cdk-lib/aws-logs';
import { Tags } from 'aws-cdk-lib';

const ecsLogGroup = new LogGroup(this, 'EcsTaskLogs', {
  logGroupName: '/ecs/my-service',
  retention: RetentionDays.TWO_WEEKS,
});
Tags.of(ecsLogGroup).add('Environment', 'production');

// Reference in task definition
const taskDef = new ecs.FargateTaskDefinition(this, 'TaskDef');
taskDef.addContainer('app', {
  logging: ecs.LogDrivers.awsLogs({
    logGroup: ecsLogGroup,
    streamPrefix: 'app',
  }),
});
```

#### CloudFormation (YAML)
```yaml
EcsLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    LogGroupName: /ecs/my-service
    RetentionInDays: 14
    Tags:
      - Key: Environment
        Value: production

TaskDefinition:
  Type: AWS::ECS::TaskDefinition
  Properties:
    ContainerDefinitions:
      - LogConfiguration:
          LogDriver: awslogs
          Options:
            awslogs-group: !Ref EcsLogGroup
            awslogs-stream-prefix: app
```

#### SAM
```yaml
# SAM doesn't natively define ECS resources, use CloudFormation syntax
EcsLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    LogGroupName: /ecs/my-service
    RetentionInDays: 14
    Tags:
      - Key: Environment
        Value: production
```

#### Terraform
```hcl
resource "aws_cloudwatch_log_group" "ecs_logs" {
  name              = "/ecs/my-service"
  retention_in_days = 14

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}

resource "aws_ecs_task_definition" "my_task" {
  container_definitions = jsonencode([{
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.ecs_logs.name
        "awslogs-stream-prefix" = "app"
      }
    }
  }])
}
```

## See also

- [ECS, EKS, and Fargate Cost Optimization Best Practices](../compute/aws-compute-containers.md) (Amazon Elastic Container Service)
- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
