---
type: "TaggingQuirk"
title: "Amplify Gen 2 Tagging Quirks"
description: "AWS Amplify Gen 2 auto-created resources and tagging patterns"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/amplify"
tree_path: "tagging/service-quirks/amplify"
aliases: ["Amplify tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** Amplify tagging

**Cost Explorer usage types:** none specific to this topic

## AWS Amplify Gen 2

### Auto-Created Resources

Amplify Gen 2 deploys via CDK under the hood. A single `defineBackend()` call creates
dozens of resources across Lambda, DynamoDB, Cognito, AppSync, S3, and CloudWatch.
**None of these resources receive cost allocation tags by default** — Amplify does not
propagate tags to its generated CloudFormation stacks unless you explicitly add them.

Common untagged resources from Amplify:
- Lambda functions (auth triggers, data resolvers, custom functions)
- CloudWatch Log Groups (auto-created by each Lambda — see Lambda section)
- DynamoDB tables (from `defineData()`)
- Cognito User Pools (from `defineAuth()`)
- S3 buckets (from `defineStorage()`)
- AppSync APIs (from `defineData()`)

### Fix: Add Tags at the Stack Level in `amplify/backend.ts`

The fix is to import CDK's `Tags` construct and apply tags to the backend stack.
This propagates to all child resources created by Amplify.

```typescript
import { defineBackend } from '@aws-amplify/backend';
import { Tags } from 'aws-cdk-lib';
import { auth } from './auth/resource';
import { data } from './data/resource';

const backend = defineBackend({ auth, data });

// Tag ALL resources in the Amplify backend
Tags.of(backend.stack).add('project', 'my-app');
Tags.of(backend.stack).add('Environment', 'production');
Tags.of(backend.stack).add('Team', 'frontend');
```

### Fix: Tag Individual Amplify Constructs

For more granular tagging (e.g., different tags per resource group):

```typescript
const backend = defineBackend({ auth, data, storage });

// Tag all resources
Tags.of(backend.stack).add('project', 'my-app');

// Tag auth resources specifically
Tags.of(backend.auth.resources.userPool).add('component', 'auth');

// Tag data resources specifically
Tags.of(backend.data.resources.tables['Todo']).add('component', 'data');
```

### Fix: Explicit Log Groups for Amplify Lambda Functions

Amplify-generated Lambda functions auto-create log groups without tags (same issue as
plain Lambda — see Lambda section). To fix this, access the underlying CDK constructs:

```typescript
import { LogGroup, RetentionDays } from 'aws-cdk-lib/aws-logs';

const backend = defineBackend({ auth, data, myFunction });

// Access the underlying Lambda function construct
const fn = backend.myFunction.resources.lambda;

// Create explicit log group with tags
new LogGroup(backend.stack, 'MyFunctionLogs', {
  logGroupName: `/aws/lambda/${fn.functionName}`,
  retention: RetentionDays.TWO_WEEKS,
});

// Stack-level tags propagate to the log group
Tags.of(backend.stack).add('project', 'my-app');
```

### Tagging Quirks

- `Tags.of(backend.stack).add()` propagates to ALL nested constructs including auto-generated ones
- Amplify Gen 2 adds `amplify:app-id` and `amplify:environment-name` tags automatically — these are for Amplify's internal tracking, not cost allocation
- If you use `defineFunction()` custom functions, each creates a Lambda + IAM role — both need tags
- Amplify's sandbox (`npx ampx sandbox`) creates resources with `amplify:deployment-type=SANDBOX` — consider excluding sandbox resources from cost tracking
- **Re-deploy required:** Tags only apply to new deployments. Existing resources need manual backfill (see CLI commands below)

### Backfill Existing Amplify Resources

After adding tags to `backend.ts`, existing resources won't be tagged until the next
deployment. To tag them immediately:

```bash
# Find all resources in the Amplify CloudFormation stack
aws cloudformation describe-stack-resources \
  --stack-name amplify-myapp-branch-main \
  --query 'StackResources[].PhysicalResourceId' \
  --output text

# Tag all Lambda functions in the stack
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key=amplify:app-id \
  --resource-type-filters lambda:function \
  --query 'ResourceTagMappingList[].ResourceARN' \
  --output text | xargs -I {} \
  aws resourcegroupstaggingapi tag-resources \
    --resource-arn-list {} \
    --tags project=my-app,Environment=production
```

## See also

- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
