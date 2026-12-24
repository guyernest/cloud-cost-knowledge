---
type: "TaggingQuirk"
title: "RDS Tagging Quirks"
description: "RDS auto-created resources, CopyTagsToSnapshot, and IaC tagging patterns"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/rds"
tree_path: "tagging/service-quirks/rds"
aliases: ["RDS tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** RDS tagging

**Cost Explorer usage types:** none specific to this topic

## RDS

### Auto-Created Resources

- **Default parameter groups** -- Created automatically, cannot be tagged.
  Fix: Create custom parameter groups with tags.

### Tagging Quirks

- **CopyTagsToSnapshot** -- When enabled, RDS copies instance/cluster tags to
  snapshots. Default varies by engine and creation method.
  Always set `CopyTagsToSnapshot: true` explicitly.
- **Read replicas** -- Inherit tags from the primary only at creation time.
  Subsequent tag changes on the primary are not propagated.
- **Automated backups** -- Do NOT inherit instance tags by default.

### Fix: Custom Parameter Groups and CopyTagsToSnapshot

#### CDK (TypeScript)
```typescript
import { DatabaseInstance, ParameterGroup } from 'aws-cdk-lib/aws-rds';
import { Tags } from 'aws-cdk-lib';

const paramGroup = new ParameterGroup(this, 'MyParamGroup', {
  engine: rds.DatabaseInstanceEngine.postgres({ version: rds.PostgresEngineVersion.VER_16 }),
});
Tags.of(paramGroup).add('Environment', 'production');

const db = new DatabaseInstance(this, 'MyDatabase', {
  parameterGroup: paramGroup,
  copyTagsToSnapshot: true,
});
Tags.of(db).add('Environment', 'production');
```

#### CloudFormation (YAML)
```yaml
MyParameterGroup:
  Type: AWS::RDS::DBParameterGroup
  Properties:
    Family: postgres16
    Description: Custom parameter group
    Tags:
      - Key: Environment
        Value: production

MyDatabase:
  Type: AWS::RDS::DBInstance
  Properties:
    DBParameterGroupName: !Ref MyParameterGroup
    CopyTagsToSnapshot: true
    Tags:
      - Key: Environment
        Value: production
```

#### SAM
```yaml
# SAM doesn't have RDS-specific resources; use CloudFormation syntax
MyParameterGroup:
  Type: AWS::RDS::DBParameterGroup
  Properties:
    Family: postgres16
    Description: Custom parameter group
    Tags:
      - Key: Environment
        Value: production
```

#### Terraform
```hcl
resource "aws_db_parameter_group" "my_params" {
  family = "postgres16"

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}

resource "aws_db_instance" "my_db" {
  parameter_group_name    = aws_db_parameter_group.my_params.name
  copy_tags_to_snapshot   = true

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
