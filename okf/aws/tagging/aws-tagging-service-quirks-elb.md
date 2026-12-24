---
type: "TaggingQuirk"
title: "Elastic Load Balancing Tagging Quirks"
description: "ELB tagging quirks for ALB, NLB, CLB, target groups, and listeners"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/elb"
tree_path: "tagging/service-quirks/elb"
aliases: ["Elastic Load Balancing tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** Elastic Load Balancing tagging

**Cost Explorer usage types:** none specific to this topic

## Elastic Load Balancing

### Tagging Quirks

- **Load Balancers (ALB/NLB/CLB)** -- Support tags.
- **Target Groups** -- Support tags.
- **Listeners** -- Do **NOT** support tags.
- **Listener Rules** -- Do **NOT** support tags.
- **Trust Store** -- Supports tags (ALB mutual TLS).

### IaC Tagging

#### CDK (TypeScript)
```typescript
import { ApplicationLoadBalancer } from 'aws-cdk-lib/aws-elasticloadbalancingv2';
import { Tags } from 'aws-cdk-lib';

const alb = new ApplicationLoadBalancer(this, 'MyALB', { /* ... */ });
Tags.of(alb).add('Environment', 'production');

// Target groups tagged via Tags.of() as well
Tags.of(targetGroup).add('Environment', 'production');
```

#### CloudFormation (YAML)
```yaml
MyALB:
  Type: AWS::ElasticLoadBalancingV2::LoadBalancer
  Properties:
    Tags:
      - Key: Environment
        Value: production

MyTargetGroup:
  Type: AWS::ElasticLoadBalancingV2::TargetGroup
  Properties:
    Tags:
      - Key: Environment
        Value: production
```

#### SAM
```yaml
# SAM doesn't have ELB-specific resources; use CloudFormation syntax
MyALB:
  Type: AWS::ElasticLoadBalancingV2::LoadBalancer
  Properties:
    Tags:
      - Key: Environment
        Value: production
```

#### Terraform
```hcl
resource "aws_lb" "my_alb" {
  name = "my-alb"

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}

resource "aws_lb_target_group" "my_tg" {
  name = "my-target-group"

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
