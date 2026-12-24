---
type: "TaggingQuirk"
title: "SNS/SQS Tagging Quirks"
description: "SNS and SQS tagging quirks including DLQ tagging"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/sns-sqs"
tree_path: "tagging/service-quirks/sns-sqs"
aliases: ["SNS and SQS tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** SNS and SQS tagging

**Cost Explorer usage types:** none specific to this topic

## SNS / SQS

### Tagging Quirks

- **SNS Topics** -- Support tags.
- **SNS Subscriptions** -- Do **NOT** support tags. There is no way to tag an SNS subscription.
- **SQS Queues** -- Support tags.
- **Dead Letter Queues (DLQs)** -- Are separate SQS queues and need their own tags.
  They do NOT inherit tags from the source queue.

### IaC Tagging (SQS with DLQ)

#### CDK (TypeScript)
```typescript
import { Queue } from 'aws-cdk-lib/aws-sqs';
import { Tags } from 'aws-cdk-lib';

const dlq = new Queue(this, 'MyDLQ');
Tags.of(dlq).add('Environment', 'production');

const queue = new Queue(this, 'MyQueue', {
  deadLetterQueue: { queue: dlq, maxReceiveCount: 3 },
});
Tags.of(queue).add('Environment', 'production');
```

#### CloudFormation (YAML)
```yaml
MyDLQ:
  Type: AWS::SQS::Queue
  Properties:
    Tags:
      - Key: Environment
        Value: production

MyQueue:
  Type: AWS::SQS::Queue
  Properties:
    RedrivePolicy:
      deadLetterTargetArn: !GetAtt MyDLQ.Arn
      maxReceiveCount: 3
    Tags:
      - Key: Environment
        Value: production
```

#### SAM
```yaml
MyDLQ:
  Type: AWS::SQS::Queue
  Properties:
    Tags:
      - Key: Environment
        Value: production

MyQueue:
  Type: AWS::SQS::Queue
  Properties:
    RedrivePolicy:
      deadLetterTargetArn: !GetAtt MyDLQ.Arn
      maxReceiveCount: 3
    Tags:
      - Key: Environment
        Value: production
```

#### Terraform
```hcl
resource "aws_sqs_queue" "my_dlq" {
  name = "my-queue-dlq"

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}

resource "aws_sqs_queue" "my_queue" {
  name                       = "my-queue"
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.my_dlq.arn
    maxReceiveCount     = 3
  })

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
