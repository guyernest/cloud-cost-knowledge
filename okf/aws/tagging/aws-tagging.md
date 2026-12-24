---
type: "Guide"
title: "AWS Tag Remediation Guide"
description: "CLI commands and IaC patterns for tag activation and assignment"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging"
tree_path: "tagging"
aliases: ["tagging", "tag-remediation", "tags"]
usage_types: []
related_patterns: []
---
**Also known as:** tagging, tag-remediation, tags

**Cost Explorer usage types:** none specific to this topic

## Activating Cost Allocation Tags

Cost allocation tags must be activated in the **management account** before they appear in Cost Explorer. This is a one-time operation per tag key.

### AWS CLI Activation

Activate a single tag:
```bash
aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status TagKey=Environment,Status=Active \
  --profile <management-account-profile>
```

Activate multiple tags at once:
```bash
aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status \
    TagKey=Environment,Status=Active \
    TagKey=Project,Status=Active \
    TagKey=Team,Status=Active \
  --profile <management-account-profile>
```

### Important Notes
- Activation takes up to 24 hours to propagate to Cost Explorer
- Only tags that exist on at least one resource can be activated
- Tags activated mid-month will only show data from the activation date forward
- Linked accounts cannot activate tags -- management account action required

## Tagging Resources via AWS CLI

### Tag a single resource:
```bash
aws resourcegroupstaggingapi tag-resources \
  --resource-arn-list arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0 \
  --tags Environment=production,Project=billing-api
```

### Tag multiple resources:
```bash
aws resourcegroupstaggingapi tag-resources \
  --resource-arn-list \
    arn:aws:lambda:us-east-1:123456789012:function:my-function-1 \
    arn:aws:lambda:us-east-1:123456789012:function:my-function-2 \
  --tags Environment=production
```

## Tagging via Infrastructure as Code

### AWS CDK (TypeScript)
Apply tags at the stack level to propagate to all resources:
```typescript
import { Tags } from 'aws-cdk-lib';

// Tag all resources in a stack
Tags.of(myStack).add('Environment', 'production');
Tags.of(myStack).add('Project', 'billing-api');
Tags.of(myStack).add('Team', 'platform');

// Tag specific constructs
Tags.of(myLambdaFunction).add('cost-center', 'engineering');
```

### AWS Amplify Gen 2
Add tags in `amplify/backend.ts`:
```typescript
import { Tags } from 'aws-cdk-lib';

const backend = defineBackend({ auth, data, ... });

// Tag all backend resources
Tags.of(backend.stack).add('Environment', 'production');
Tags.of(backend.stack).add('Project', 'my-app');
```

### CloudFormation
Add to any resource definition:
```yaml
Resources:
  MyFunction:
    Type: AWS::Lambda::Function
    Properties:
      # ... function config ...
      Tags:
        - Key: Environment
          Value: production
        - Key: Project
          Value: billing-api
```

## Tag Value Standardization

Common inconsistencies to fix:

| Inconsistent Values | Recommended Standard | Why |
|---------------------|---------------------|-----|
| prod, production, PROD | production | Lowercase, full word |
| dev, development, DEV | development | Consistent with production |
| staging, stg, stage | staging | Most common convention |
| qa, QA, testing | testing | Descriptive, lowercase |

### Bulk rename strategy:
1. Query resources with the old value
2. Retag with the standard value
3. The old tag value is automatically replaced

```bash
# Find resources with inconsistent value
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key=Environment,Values=prod

# Retag with standard value
aws resourcegroupstaggingapi tag-resources \
  --resource-arn-list <arns-from-above> \
  --tags Environment=production
```

## Verification

After activating tags, verify with:
```bash
# Check activated tags (management account)
aws ce list-cost-allocation-tags --status Active

# Check tag values in billing (takes 24h after activation)
aws ce get-tags --time-period Start=2026-03-01,End=2026-03-21 --tag-key Environment
```

After tagging resources, verify with:
```bash
# Check a specific resource's tags
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key=Environment \
  --resource-type-filters lambda:function

# Count tagged resources
aws resourcegroupstaggingapi get-tag-values --key Environment
```
