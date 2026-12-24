---
type: "TaggingQuirk"
title: "EC2 Tagging Quirks"
description: "EC2 tag propagation patterns for ASGs, EBS volumes, and launch templates"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/ec2"
tree_path: "tagging/service-quirks/ec2"
aliases: ["EC2 tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** EC2 tagging

**Cost Explorer usage types:** none specific to this topic

## EC2

### Tagging Quirks

- **Auto Scaling Groups** -- Tags need `PropagateAtLaunch: true` to propagate to
  launched instances. Without this, ASG-launched instances are untagged.
- **EBS Volumes** -- Need `TagSpecifications` with resource type `volume` in
  `RunInstances` or launch template. Volumes created without tag specifications
  are untagged even when the instance is tagged.
- **Elastic IPs** -- Support tags but are often overlooked.
- **Security Groups** -- Support tags.
- **Network Interfaces** -- Support tags but ephemeral ENIs (from Fargate, Lambda VPC)
  cannot be pre-tagged.

### Fix: Tag Propagation Patterns

#### CDK (TypeScript)
```typescript
import { AutoScalingGroup } from 'aws-cdk-lib/aws-autoscaling';
import { Tags } from 'aws-cdk-lib';

const asg = new AutoScalingGroup(this, 'MyASG', { /* ... */ });
// CDK automatically sets PropagateAtLaunch for Tags.of()
Tags.of(asg).add('Environment', 'production');

// For launch templates with EBS
const lt = new ec2.LaunchTemplate(this, 'LaunchTemplate', {
  blockDevices: [{
    deviceName: '/dev/xvda',
    volume: ec2.BlockDeviceVolume.ebs(20),
  }],
});
Tags.of(lt).add('Environment', 'production');
```

#### CloudFormation (YAML)
```yaml
MyASG:
  Type: AWS::AutoScaling::AutoScalingGroup
  Properties:
    Tags:
      - Key: Environment
        Value: production
        PropagateAtLaunch: true
      - Key: Project
        Value: my-project
        PropagateAtLaunch: true

MyLaunchTemplate:
  Type: AWS::EC2::LaunchTemplate
  Properties:
    LaunchTemplateData:
      TagSpecifications:
        - ResourceType: instance
          Tags:
            - Key: Environment
              Value: production
        - ResourceType: volume
          Tags:
            - Key: Environment
              Value: production
```

#### SAM
```yaml
# SAM doesn't have EC2-specific resources; use CloudFormation syntax
MyLaunchTemplate:
  Type: AWS::EC2::LaunchTemplate
  Properties:
    LaunchTemplateData:
      TagSpecifications:
        - ResourceType: instance
          Tags:
            - Key: Environment
              Value: production
        - ResourceType: volume
          Tags:
            - Key: Environment
              Value: production
```

#### Terraform
```hcl
resource "aws_autoscaling_group" "my_asg" {
  tag {
    key                 = "Environment"
    value               = "production"
    propagate_at_launch = true
  }

  tag {
    key                 = "Project"
    value               = "my-project"
    propagate_at_launch = true
  }
}

resource "aws_launch_template" "my_lt" {
  tag_specifications {
    resource_type = "instance"
    tags = {
      Environment = "production"
    }
  }

  tag_specifications {
    resource_type = "volume"
    tags = {
      Environment = "production"
    }
  }
}
```

## See also

- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
