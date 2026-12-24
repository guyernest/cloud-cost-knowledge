---
type: "TaggingQuirk"
title: "Lambda Tagging Quirks"
description: "Lambda auto-created resources and IaC tagging patterns"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/lambda"
tree_path: "tagging/service-quirks/lambda"
aliases: ["Lambda tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** Lambda tagging

**Cost Explorer usage types:** none specific to this topic

## Lambda (AWS::Lambda::Function)

### Auto-Created Resources

Lambda automatically creates a CloudWatch Log Group at `/aws/lambda/{function-name}` on
first invocation. This log group is created via a **service-linked role**, not your
deployment role, so it does **not** inherit the Lambda function's tags.

**Why this matters:** CloudWatch Log Groups created by Lambda appear as untagged resources
in your tag coverage analysis, even when the Lambda function itself is properly tagged.
This is one of the most common sources of tag coverage gaps.

### Fix: Create Explicit Log Group in IaC

The correct fix is to define the Log Group explicitly in your IaC with tags, and configure
Lambda to use it. Lambda will detect the existing log group and skip auto-creation.

#### CDK (TypeScript)
```typescript
import { Function, Runtime } from 'aws-cdk-lib/aws-lambda';
import { LogGroup, RetentionDays } from 'aws-cdk-lib/aws-logs';
import { Tags } from 'aws-cdk-lib';

// Create explicit log group with tags
const logGroup = new LogGroup(this, 'MyFunctionLogs', {
  logGroupName: `/aws/lambda/${myFunction.functionName}`,
  retention: RetentionDays.TWO_WEEKS,
});
Tags.of(logGroup).add('Environment', 'production');
Tags.of(logGroup).add('Project', 'my-project');
```

#### CloudFormation (YAML)
```yaml
MyFunctionLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    LogGroupName: !Sub '/aws/lambda/${MyFunction}'
    RetentionInDays: 14
    Tags:
      - Key: Environment
        Value: production
      - Key: Project
        Value: my-project
```

#### SAM
```yaml
MyFunctionLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    LogGroupName: !Sub '/aws/lambda/${MyFunction}'
    RetentionInDays: 14
    Tags:
      - Key: Environment
        Value: production
      - Key: Project
        Value: my-project

MyFunction:
  Type: AWS::Serverless::Function
  DependsOn: MyFunctionLogGroup
  Properties:
    # ... function config ...
```

#### Terraform
```hcl
resource "aws_cloudwatch_log_group" "my_function" {
  name              = "/aws/lambda/${aws_lambda_function.my_function.function_name}"
  retention_in_days = 14

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [AWS Lambda Cost Optimization Best Practices](../compute/aws-compute-lambda.md) (AWS Lambda)
