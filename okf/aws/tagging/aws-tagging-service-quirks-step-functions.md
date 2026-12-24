---
type: "TaggingQuirk"
title: "Step Functions Tagging Quirks"
description: "Step Functions auto-created log groups and IaC tagging patterns"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/step-functions"
tree_path: "tagging/service-quirks/step-functions"
aliases: ["Step Functions tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** Step Functions tagging

**Cost Explorer usage types:** none specific to this topic

## Step Functions

### Auto-Created Resources

When logging is enabled, Step Functions creates a CloudWatch Log Group. The log group
is created by the service and does not inherit the state machine's tags.

### Fix: Explicit Log Group

#### CDK (TypeScript)
```typescript
import { LogGroup, RetentionDays } from 'aws-cdk-lib/aws-logs';
import { Tags } from 'aws-cdk-lib';

const sfnLogGroup = new LogGroup(this, 'SfnLogs', {
  retention: RetentionDays.TWO_WEEKS,
});
Tags.of(sfnLogGroup).add('Environment', 'production');

const stateMachine = new sfn.StateMachine(this, 'MyStateMachine', {
  logs: { destination: sfnLogGroup, level: sfn.LogLevel.ALL },
});
```

#### CloudFormation (YAML)
```yaml
StepFunctionLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    RetentionInDays: 14
    Tags:
      - Key: Environment
        Value: production

MyStateMachine:
  Type: AWS::StepFunctions::StateMachine
  Properties:
    LoggingConfiguration:
      Destinations:
        - CloudWatchLogsLogGroup:
            LogGroupArn: !GetAtt StepFunctionLogGroup.Arn
      Level: ALL
```

#### SAM
```yaml
StepFunctionLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    RetentionInDays: 14
    Tags:
      - Key: Environment
        Value: production
```

#### Terraform
```hcl
resource "aws_cloudwatch_log_group" "sfn_logs" {
  name              = "/aws/states/my-state-machine"
  retention_in_days = 14

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [AWS Step Functions Cost Optimization Best Practices](../serverless/aws-serverless-step-functions.md) (AWS Step Functions)
