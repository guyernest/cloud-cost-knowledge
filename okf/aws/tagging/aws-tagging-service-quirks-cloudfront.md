---
type: "TaggingQuirk"
title: "CloudFront Tagging Quirks"
description: "CloudFront tagging quirks for distributions, policies, and functions"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/cloudfront"
tree_path: "tagging/service-quirks/cloudfront"
aliases: ["CloudFront tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** CloudFront tagging

**Cost Explorer usage types:** none specific to this topic

## CloudFront

### Tagging Quirks

- **Distributions** -- Support tags.
- **Cache Policies** -- Do **NOT** support tags.
- **Origin Request Policies** -- Do **NOT** support tags.
- **Response Headers Policies** -- Do **NOT** support tags.
- **Functions (CloudFront Functions)** -- Do **NOT** support tags.
- **Behaviors** -- Not standalone resources; configured within the distribution.
- **Origins** -- Not standalone resources; configured within the distribution.

### IaC Tagging

#### CDK (TypeScript)
```typescript
import { Distribution } from 'aws-cdk-lib/aws-cloudfront';
import { Tags } from 'aws-cdk-lib';

const distro = new Distribution(this, 'MyDistribution', { /* ... */ });
Tags.of(distro).add('Environment', 'production');
Tags.of(distro).add('Project', 'my-project');
```

#### CloudFormation (YAML)
```yaml
MyDistribution:
  Type: AWS::CloudFront::Distribution
  Properties:
    DistributionConfig:
      # ... distribution config ...
    Tags:
      - Key: Environment
        Value: production
      - Key: Project
        Value: my-project
```

#### SAM
```yaml
# SAM doesn't have CloudFront-specific resources; use CloudFormation syntax
MyDistribution:
  Type: AWS::CloudFront::Distribution
  Properties:
    DistributionConfig:
      # ... distribution config ...
    Tags:
      - Key: Environment
        Value: production
```

#### Terraform
```hcl
resource "aws_cloudfront_distribution" "my_distro" {
  # ... distribution config ...

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [Amazon CloudFront Cost Optimization Best Practices](../networking/aws-networking-cloudfront.md) (Amazon CloudFront)
- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
