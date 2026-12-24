---
type: "TaggingQuirk"
title: "S3 Tagging Quirks"
description: "S3 resource tagging quirks and IaC patterns"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/s3"
tree_path: "tagging/service-quirks/s3"
aliases: ["S3 tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** S3 tagging

**Cost Explorer usage types:** none specific to this topic

## S3

### Tagging Quirks

- **Buckets** -- Support up to 50 tags per bucket.
- **Objects** -- Do **NOT** inherit bucket tags. Object tags are independent and must
  be set per-object (usually via lifecycle rules or application logic).
- **S3 Intelligent-Tiering configurations** -- Support tags.
- **Access Points** -- Support tags independently from the bucket.

### IaC Tagging

#### CDK (TypeScript)
```typescript
import { Bucket } from 'aws-cdk-lib/aws-s3';
import { Tags } from 'aws-cdk-lib';

const bucket = new Bucket(this, 'MyBucket');
Tags.of(bucket).add('Environment', 'production');
Tags.of(bucket).add('Project', 'my-project');
```

#### CloudFormation (YAML)
```yaml
MyBucket:
  Type: AWS::S3::Bucket
  Properties:
    Tags:
      - Key: Environment
        Value: production
      - Key: Project
        Value: my-project
```

#### SAM
```yaml
# Same as CloudFormation -- SAM passes through S3 resources
MyBucket:
  Type: AWS::S3::Bucket
  Properties:
    Tags:
      - Key: Environment
        Value: production
```

#### Terraform
```hcl
resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-bucket-name"

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
