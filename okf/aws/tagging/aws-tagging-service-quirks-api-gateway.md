---
type: "TaggingQuirk"
title: "API Gateway Tagging Quirks"
description: "API Gateway auto-created resources and IaC tagging patterns"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/api-gateway"
tree_path: "tagging/service-quirks/api-gateway"
aliases: ["API Gateway tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** API Gateway tagging

**Cost Explorer usage types:** none specific to this topic

## API Gateway (AWS::ApiGateway / AWS::ApiGatewayV2)

### Auto-Created Resources

API Gateway creates CloudWatch Log Groups for:
- **Execution logs:** `API-Gateway-Execution-Logs_{rest-api-id}/{stage-name}`
- **Access logs:** Custom log group specified in stage configuration

These log groups are created by the API Gateway service and do not inherit API tags.

### Fix: Create Explicit Log Groups

#### CDK (TypeScript)
```typescript
import { LogGroup, RetentionDays } from 'aws-cdk-lib/aws-logs';
import { Tags } from 'aws-cdk-lib';

const apiLogGroup = new LogGroup(this, 'ApiAccessLogs', {
  retention: RetentionDays.ONE_MONTH,
});
Tags.of(apiLogGroup).add('Environment', 'production');

// Use in API stage
const stage = api.deploymentStage;
stage.node.defaultChild.addPropertyOverride('AccessLogSetting.DestinationArn', apiLogGroup.logGroupArn);
```

#### CloudFormation (YAML)
```yaml
ApiAccessLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    RetentionInDays: 30
    Tags:
      - Key: Environment
        Value: production
```

#### SAM
```yaml
ApiAccessLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    RetentionInDays: 30
    Tags:
      - Key: Environment
        Value: production

MyApi:
  Type: AWS::Serverless::Api
  Properties:
    AccessLogSetting:
      DestinationArn: !GetAtt ApiAccessLogGroup.Arn
```

#### Terraform
```hcl
resource "aws_cloudwatch_log_group" "api_access" {
  name              = "/aws/apigateway/${aws_api_gateway_rest_api.my_api.name}/access"
  retention_in_days = 30

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [Amazon API Gateway Cost Optimization Best Practices](../serverless/aws-serverless-api-gateway.md) (Amazon API Gateway)
