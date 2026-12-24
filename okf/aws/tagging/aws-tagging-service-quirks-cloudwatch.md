---
type: "TaggingQuirk"
title: "CloudWatch Tagging Quirks"
description: "CloudWatch resource tagging quirks"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks/cloudwatch"
tree_path: "tagging/service-quirks/cloudwatch"
aliases: ["CloudWatch tagging"]
usage_types: []
related_patterns: []
---
**Also known as:** CloudWatch tagging

**Cost Explorer usage types:** none specific to this topic

## CloudWatch

### Tagging Quirks

- **Log Groups** -- Support tags. Commonly untagged because they are auto-created by other services (Lambda, API Gateway, ECS).
- **Alarms** -- Support tags. Apply via IaC or CLI.
- **Dashboards** -- Support tags.
- **Metric Filters** -- Do **NOT** support tags. There is no way to tag a metric filter.
- **Metric Streams** -- Support tags.

### Common Issue

CloudWatch Log Groups are the #1 source of untagged resources because they are
auto-created by Lambda, API Gateway, ECS, and Step Functions. The fix is always
the same: create the Log Group explicitly in your IaC before the service that
uses it. See the Lambda, API Gateway, ECS, and Step Functions sections.

## See also

- [Amazon CloudWatch Cost Optimization Best Practices](../observability/aws-observability-cloudwatch.md) (Amazon CloudWatch)
- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
