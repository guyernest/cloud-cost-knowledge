---
type: "ServiceGuide"
title: "Amazon S3 Cost Optimization Best Practices"
description: "Best practices for optimizing Amazon S3 costs"
status: "unverified"
tags: ["storage", "prices-as-of-2026-12-31"]
sources:
  - resource: "urn:cost-coach:knowledge:storage/s3"
  - resource: "https://aws.amazon.com/s3/pricing/"
  - resource: "https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html"
  - resource: "https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/us-east-1/index.csv"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3GlacierDeepArchive/current/us-east-1/index.csv"
  - resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/us-east-1/index.csv"
tree_path: "storage/s3"
aliases: ["Amazon Simple Storage Service", "Amazon S3", "S3"]
usage_types: ["TimedStorage-ByteHrs", "Requests-Tier1", "Requests-Tier2"]
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Amazon Simple Storage Service, Amazon S3, S3

**Cost Explorer usage types:** `TimedStorage-ByteHrs`, `Requests-Tier1`, `Requests-Tier2`

## Top Cost Drivers

1. **Storage by storage class** — S3 Standard costs $0.023/GB/month. S3 Standard-IA costs $0.0125/GB/month (but with a 128 KB minimum and a 30-day minimum storage duration). S3 Glacier Instant Retrieval costs $0.004/GB/month. Objects remaining in S3 Standard indefinitely are the most common source of avoidable S3 spend.
2. **Request costs** — PUT/COPY/POST/LIST requests cost $0.005 per 1,000; GET/HEAD requests cost $0.0004 per 1,000 for Standard. S3 Standard-IA and the Glacier classes have higher request costs. High-frequency LIST operations on large buckets can accumulate significant request charges.
3. **Data retrieval fees** — S3 Standard has no retrieval fees. S3 Standard-IA charges $0.01/GB retrieved. S3 Glacier Flexible Retrieval costs nothing for bulk retrieval and $0.01-$0.03/GB retrieved for standard and expedited retrieval. Workloads that retrieve IA/Glacier data frequently pay more than they would with Standard storage.
4. **Data transfer and replication** — S3 Cross-Region Replication (CRR) charges data transfer at $0.02/GB from us-east-1 to most other regions, in addition to storage in both regions. Same-Region Replication (SRR) avoids transfer fees. S3 internet egress costs $0.05-$0.09/GB depending on volume.
5. **S3 Intelligent-Tiering monitoring fee** — Objects in S3 Intelligent-Tiering incur a $0.0025/1,000 objects monthly monitoring fee. Objects smaller than 128 KB are not monitored, pay no fee and always stay at the Frequent Access rate. For objects only a little larger than 128 KB, the fee can exceed the storage savings.
6. **Lifecycle transition requests** — Each lifecycle transition is charged as a request: in us-east-1, $0.01 per 1,000 objects moved to S3 Standard-IA, $0.02 to Glacier Instant Retrieval, $0.03 to Glacier Flexible Retrieval and $0.05 to Glacier Deep Archive. A small object pays the same fee as a large one, so moving 10 million small objects to Deep Archive costs $500 in fees, however little data they hold. By default, lifecycle rules do not move objects smaller than 128 KB.

*Prices as of 2026-12-31; check the AWS pricing page.*

Prices may vary by region.

## Quick Wins

1. **Add lifecycle policies to age objects to cheaper storage classes** — For objects older than 30 days that are rarely accessed, transition to S3 Standard-IA. For objects older than 90 days, transition to Glacier Instant Retrieval. For compliance archives, use Glacier Deep Archive ($0.00099/GB/month). Configure via S3 Console → Bucket → Management → Lifecycle rules.
2. **Delete incomplete multipart uploads** — Multipart uploads that were started but never completed continue to incur storage charges for the uploaded parts. Add a lifecycle rule: `AbortIncompleteMultipartUpload` after 7 days. This is free to configure and can reclaim significant storage for buckets with high upload activity.
3. **Enable S3 Intelligent-Tiering for unknown access patterns** — For buckets where access patterns are unpredictable, S3 Intelligent-Tiering automatically moves objects to cheaper tiers after 30 days of inactivity. Best suited for objects > 128 KB with uncertain access frequency.
4. **Remove delete markers and expired object versions** — Versioned buckets accumulate non-current versions and delete markers that count as stored data. Add lifecycle rules to expire non-current versions after 30-90 days and clean up expired delete markers.

## Optimization Strategies

1. **Run S3 Storage Class Analysis before committing to lifecycle rules** — S3 Storage Class Analysis tracks object access patterns over 30-90 days and generates a report recommending lifecycle transitions. Enable it on each major bucket before manually setting transition thresholds. The analysis costs $0.10 per million objects monitored, and it surfaces data that prevents incorrect transitions (e.g., transitioning objects that are actually accessed daily to IA, which would increase costs due to retrieval fees).

2. **Use S3 Inventory instead of repeated LIST operations** — If your application or ETL pipeline uses frequent `ListObjects` or `ListObjectsV2` calls to enumerate buckets, replace them with S3 Inventory reports (daily or weekly CSV/Parquet files in S3). Inventory costs $0.0025/million objects listed — far cheaper than repeated API calls for large buckets.

3. **Evaluate S3 Glacier Deep Archive for long-term compliance data** — Regulatory data that must be retained for 7+ years but rarely accessed is the ideal fit for Glacier Deep Archive ($0.00099/GB/month). A 1 TB (1,024 GB) archive costs about $1.01/month. Retrieval takes 12 hours (standard) or 48 hours (bulk), so this tier is only appropriate for true archive data.

4. **Use S3 Batch Operations for bulk transitions** — Instead of writing custom Lambda functions to process millions of objects, S3 Batch Operations can invoke storage class transitions, tag updates, or custom Lambda functions at scale. Batch Operations cost $0.25 per job + $1.00 per million objects processed.

5. **Optimize CRR: replicate only what is necessary** — Cross-Region Replication with `ReplicateAll` copies every object and every version. Use replication filter rules to limit CRR to specific prefixes or tags (e.g., only replicate objects tagged `env=prod`). This reduces both data transfer and storage costs in the destination region.

6. **Consolidate small objects before storing** — Standard-IA and Glacier Instant Retrieval bill at least 128 KB for each object, and Glacier Flexible Retrieval and Glacier Deep Archive add 40 KB of metadata to each object, so millions of tiny files (logs, metrics, events) can cost more per byte there than in Standard. Consolidate small objects into larger archives (e.g., Parquet files, .tar.gz) before transitioning to cheaper tiers.

## Monitoring Checklist

- Enable S3 Storage Lens at the organization level (free tier available) to get a unified view of storage class distribution, request patterns, and incomplete multipart uploads across all buckets.
- Set CloudWatch alarms on `BucketSizeBytes` per storage class to detect unexpected storage growth in Standard vs IA tiers.
- Review `PutRequests` and `GetRequests` metrics per bucket to identify high-request buckets where request costs may exceed storage costs. These buckets may benefit from a CloudFront distribution (cache GET requests).
- Run S3 Storage Class Analysis on your top 5 buckets by cost and review recommendations after 30 days.
- Check for incomplete multipart uploads monthly: `aws s3api list-multipart-uploads --bucket <name>`. Incomplete uploads count as billable storage until explicitly aborted.
- Review S3 Replication rules quarterly. If the destination region is no longer needed, disable CRR to stop paying data transfer and dual-region storage costs.

## Cost Calculation Reference

| Storage Class | Per GB/month | Minimum Billed Size | Min Storage Duration |
|---------------|-------------|-----------------|---------------------|
| S3 Standard | $0.023 | None | None |
| S3 Standard-IA | $0.0125 | 128 KB | 30 days |
| S3 Glacier Instant | $0.004 | 128 KB | 90 days |
| S3 Glacier Flexible | $0.0036 | None; 40 KB added per object | 90 days |
| S3 Glacier Deep Archive | $0.00099 | None; 40 KB added per object | 180 days |
| S3 Intelligent-Tiering | $0.023 (frequent) / $0.0125 (infrequent) | None; only objects of 128 KB and more change tier | None |

*Of the 40 KB added by Glacier Flexible Retrieval and Deep Archive, 8 KB is billed at the S3 Standard rate. GET requests from IA/Glacier add retrieval fees on top of storage costs. Verify current pricing at https://aws.amazon.com/s3/pricing/*

## See also

- [Amazon CloudFront Cost Optimization Best Practices](../networking/aws-networking-cloudfront.md) (Amazon CloudFront)
