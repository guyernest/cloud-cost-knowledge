---
type: "TaggingQuirk"
title: "DynamoDB Tagging Quirks"
description: "DynamoDB tagging quirks for tables, backups, and global tables"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/dynamodb"
tree_path: "tagging/service-quirks/dynamodb"
aliases: ["DynamoDB tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** DynamoDB tagging

**Cost Explorer usage types:** none specific to this topic

## DynamoDB

### Tagging Quirks

- **Tables** -- Support tags. Apply at creation time or after.
- **Backups** -- Do **NOT** inherit table tags. On-demand backups have no tag support.
  PITR (Point-in-Time Recovery) restores do NOT carry over tags from the source table.
- **Global Tables** -- Tags are replicated across regions when using the new
  global table version (2019.11.21+).
- **DAX Clusters** -- Support tags independently from the DynamoDB table.

### IaC Tagging

#### CDK (TypeScript)
```typescript
import { Table } from 'aws-cdk-lib/aws-dynamodb';
import { Tags } from 'aws-cdk-lib';

const table = new Table(this, 'MyTable', { /* ... */ });
Tags.of(table).add('Environment', 'production');
Tags.of(table).add('Project', 'my-project');
```

#### CloudFormation (YAML)
```yaml
MyTable:
  Type: AWS::DynamoDB::Table
  Properties:
    Tags:
      - Key: Environment
        Value: production
      - Key: Project
        Value: my-project
```

#### SAM
```yaml
MyTable:
  Type: AWS::DynamoDB::Table
  Properties:
    Tags:
      - Key: Environment
        Value: production
```

#### Terraform
```hcl
resource "aws_dynamodb_table" "my_table" {
  name = "my-table"

  tags = {
    Environment = "production"
    Project     = "my-project"
  }
}
```

## See also

- [Amazon DynamoDB Cost Optimization Best Practices](../databases/aws-databases-dynamodb.md) (Amazon DynamoDB)
- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
