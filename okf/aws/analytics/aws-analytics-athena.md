---
type: "ServiceGuide"
title: "Amazon Athena Cost Optimization Best Practices"
description: "Helps reduce the data Athena queries scan, using columnar formats, partitioning, result reuse and provisioned capacity."
status: "unverified"
tags: ["analytics", "prices-as-of-2026-04-03"]
sources:
  - resource: "urn:cost-coach:knowledge:analytics/athena"
tree_path: "analytics/athena"
aliases: ["Amazon Athena", "Athena"]
usage_types: ["DataScanned"]
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** Amazon Athena, Athena

**Cost Explorer usage types:** `DataScanned`

*Prices as of 2026-04-03; check the AWS pricing page.*

## Top Cost Drivers

1. **Data scanned per query** — Athena charges $5.00 per TB of data scanned. This is the only significant cost dimension. A query scanning 100 GB of uncompressed CSV costs $0.50. The same query on compressed, columnar Parquet might scan only 5 GB, costing $0.025 — a 20x reduction.
2. **Full table scans** — Queries without partition pruning or predicate pushdown scan the entire dataset. A 10 TB table scanned by every query costs $50/query. With proper partitioning and columnar format, the same query might scan only 50 GB ($0.25).
3. **Repeated queries on the same data** — Analytics dashboards and BI tools that re-run the same Athena queries hourly or daily pay full scan costs each time, even if the underlying data hasn't changed.
4. **Uncompressed or row-oriented formats** — CSV, JSON, and TSV files cannot leverage column pruning. Athena must read every byte even if the query only needs 2 columns out of 50.

*Current pricing: $5.00 per TB scanned in us-east-1. DDL statements and failed queries are free.*

## Quick Wins

1. **Convert data to Apache Parquet or ORC** — Columnar formats enable Athena to read only the columns referenced in the query. A 50-column CSV table where queries typically use 5 columns sees approximately 90% scan reduction with Parquet. Use AWS Glue ETL, a CTAS query in Athena itself, or Apache Spark to convert. Parquet also compresses 3-5x better than CSV.
2. **Partition data by time dimensions** — Partition tables by year/month/day (or year/month at minimum). A query with `WHERE year='2025' AND month='03'` scans only that partition instead of the entire history. Use Hive-style partitioning: `s3://bucket/table/year=2025/month=03/day=01/`.
3. **Use LIMIT with columnar formats** — On Parquet/ORC data, `SELECT * FROM table LIMIT 100` reads only enough row groups to satisfy the limit. On CSV, Athena must still scan the full file.
4. **Enable query result reuse** — Athena can reuse results from identical queries within a configurable time window (up to 60 minutes). Enable this for dashboard queries that run on a schedule against slowly-changing data.

## Optimization Strategies

1. **Use CTAS (CREATE TABLE AS SELECT) to materialize expensive queries** — If a complex join or aggregation is queried repeatedly, materialize the result as a new Parquet table with CTAS. Subsequent queries scan the smaller materialized table instead of the raw data. CTAS itself incurs one scan cost, but eliminates repeated scans. Schedule CTAS refresh with EventBridge + Step Functions.

2. **Compress data with Snappy or ZSTD** — Parquet files default to Snappy compression. ZSTD provides 20-30% better compression ratio at slightly higher CPU cost. For archival/batch analytics, ZSTD reduces scan costs further. Set `write_compression = 'ZSTD'` in CTAS or Glue ETL jobs.

3. **Right-size Parquet files (128-512 MB each)** — Too many small files (< 10 MB) increase S3 GET request overhead and reduce Parquet read efficiency. Too few large files (> 1 GB) reduce parallelism. Target 128-512 MB per file. Use Glue ETL `groupFiles` or Spark `coalesce()` to consolidate small files.

4. **Use partition projection instead of MSCK REPAIR** — For time-partitioned tables, partition projection lets Athena infer partition locations from a pattern instead of querying the Glue Catalog. This eliminates `MSCK REPAIR TABLE` latency and reduces query planning time for tables with thousands of partitions.

5. **Consider Athena Provisioned Capacity for high-volume workloads** — If your team runs hundreds of queries/day scanning > 10 TB total, Athena Provisioned Capacity ($12.879/DPU-hour in 24hr blocks) may be cheaper than per-query pricing. A 24-DPU reservation costs ~$309/day and provides dedicated compute — do the math against your daily scan volume to decide.

6. **Use predicate pushdown with bucketing** — For frequently filtered columns (e.g., `customer_id`, `region`), bucketing distributes data across files by hash value. A query filtering on `customer_id = 'abc'` reads only the relevant bucket files. Combine bucketing with partitioning for maximum scan reduction.

## Monitoring Checklist

- Review `DataScannedInBytes` per query in Athena Query History. Sort by data scanned to find the most expensive queries.
- Set CloudWatch alarms on `ProcessedBytes` to detect runaway queries that scan more data than expected.
- Track monthly Athena spend in Cost Explorer. If it exceeds $500/month, evaluate conversion to Parquet/partitioning or Provisioned Capacity.
- Audit tables in Glue Catalog for `InputFormat`: tables still using CSV/JSON input formats are prime candidates for Parquet conversion.
- Check average data scanned per query over time — it should decrease as you optimize formats and partitioning.

## Cost Calculation Reference

| Scenario | Data Scanned | Cost per Query |
|----------|-------------|----------------|
| 100 GB CSV, full scan | 100 GB | $0.50 |
| 100 GB Parquet (5 of 50 cols) | ~10 GB | $0.05 |
| 100 GB Parquet + partition pruning | ~1 GB | $0.005 |
| 100 GB Parquet + partition + compression | ~0.3 GB | $0.0015 |

*The combination of columnar format + partitioning + compression typically reduces Athena costs by 95-99% compared to scanning raw CSV.*

## See also

- [AWS Glue Cost Optimization Best Practices](aws-analytics-glue.md) (AWS Glue)
