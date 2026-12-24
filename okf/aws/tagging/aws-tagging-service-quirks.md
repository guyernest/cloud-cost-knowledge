---
type: "Guide"
title: "AWS Service Tagging Knowledge Base"
description: "AWS service-specific tagging quirks, auto-created resources, and IaC code snippets"
status: "unverified"
tags: ["tagging"]
sources:
  - resource: "urn:cost-coach:knowledge:tagging/service-quirks"
tree_path: "tagging/service-quirks"
aliases: ["Tagging service quirks"]
usage_types: []
related_patterns: []
---
**Also known as:** Tagging service quirks

**Cost Explorer usage types:** none specific to this topic

## How to Use This Guide

This knowledge base covers AWS service-specific tagging quirks, auto-created resources,
and IaC code snippets. When helping a user improve tag coverage:

1. Identify which services have untagged resources from the tag coverage analysis
2. Check the relevant service section below for auto-created resource patterns
3. Use the IaC detection hierarchy to determine the user's deployment tool
4. Provide the matching IaC code snippet adapted to their specific resource names and tag values
5. For auto-created resources, guide users to create explicit IaC constructs with tags

## IaC Detection Hierarchy

Detect the user's IaC tool from existing resource tags (available from discover_tags output):

1. **CDK** -- `aws:cdk:id` tag present on resources
2. **Amplify Gen2** -- `amplify:app-id` tag present on resources
3. **SAM** -- `lambda:createdBy` tag with value `"SAM"` on Lambda functions
4. **CloudFormation** -- `aws:cloudformation:stack-name` tag present but no CDK/Amplify/SAM indicators
5. **Manual or Terraform** -- No CloudFormation-family tags present
   - **Terraform indicator:** `ManagedBy` or `managedby` tag with value `"terraform"`

**Note:** Detection is suggestive. Always confirm with the user -- they may use multiple
tools or have migrated between tools. When in doubt, provide snippets for all applicable tools.

## See also

- [AWS Tag Remediation Guide](aws-tagging.md) (tagging)
