---
type: "CrossServicePattern"
title: "AWS Savings Plans: Commit for Compute Discounts"
description: "AWS Savings Plans: types, term × payment tradeoffs, sizing strategy, RI precedence, and monitoring signals for committed-spend compute discounts"
status: "unverified"
tags: ["cross-service", "prices-as-of-2026-04-21"]
sources:
  - resource: "urn:cost-coach:knowledge:_cross_service/savings-plans"
tree_path: "_cross_service/savings-plans"
aliases: ["Savings Plans", "SavingsPlans", "Savings Plan", "AWS Savings Plans", "Compute Savings Plan", "Compute Savings Plans", "EC2 Instance Savings Plan", "EC2 Instance Savings Plans", "SageMaker Savings Plan", "SageMaker Savings Plans", "aws-savings-plans"]
usage_types: []
related_patterns: ["right-sizing"]
prices_as_of: "2026-04-21"
---
**Also known as:** Savings Plans, SavingsPlans, Savings Plan, AWS Savings Plans, Compute Savings Plan, Compute Savings Plans, EC2 Instance Savings Plan, EC2 Instance Savings Plans, SageMaker Savings Plan, SageMaker Savings Plans, aws-savings-plans

**Cost Explorer usage types:** none specific to this topic

Savings Plans (SPs) are committed-spend contracts that trade flexibility for discount. You promise AWS a steady hourly spend ($/hr) for one or three years, and in exchange AWS applies a discounted rate to eligible compute usage up to that commitment. Anything over the commitment bills at on-demand; anything under is still paid for. The central tradeoff is: how much steady compute can you safely promise, and for how long?

## Three Savings Plan Types

| Type | Covers | Flexibility | Max Discount |
|------|--------|-------------|--------------|
| **Compute Savings Plan** | EC2 (any family/size/AZ/region/OS/tenancy), AWS Fargate, AWS Lambda | Highest — switches automatically as workloads shift | up to 66% |
| **EC2 Instance Savings Plan** | EC2 only; one chosen instance family in one chosen region (size/OS/tenancy flexible within that family) | Medium — locked to family + region | up to 72% |
| **SageMaker AI Savings Plan** | SageMaker instance usage across any family/size/component/region | High within SageMaker | ~64% |

Rates change. Verify current ceilings at https://aws.amazon.com/savingsplans/pricing/.

Compute Savings Plans are the right default for most customers. The extra ~6 points from EC2 Instance SP rarely justify giving up Fargate/Lambda coverage and automatic family migration. Buy EC2 Instance SP only when you are sure a specific family in a specific region will run for the full term.

## Term and Payment Options

Two commitment terms: **1-year** (365 days) or **3-year** (1,095 days). The 3-year term unlocks the advertised ceiling discounts (66% Compute, 72% EC2 Instance); 1-year terms typically land in the 25–40% range depending on payment option and instance family.

Three payment options, identical across SP types:

- **All Upfront** — full commitment paid at purchase. Highest discount in the band.
- **Partial Upfront** — 50% at purchase, remainder monthly. A few percentage points less than All Upfront.
- **No Upfront** — monthly billing only. A few percentage points less than Partial Upfront.

Commitment granularity is $/hour with a minimum of $0.001/hr. The spread between payment options varies by instance family and term; do not quote precise deltas without checking the AWS pricing calculator.

## Sizing the Commitment

The central question: *what $/hr should you commit?* The guiding principle is **cover the floor, not the ceiling**.

1. **Measure the baseline.** Look at the 5th-percentile of hourly compute-eligible spend (EC2 on-demand + Fargate + Lambda) over the past 30–60 days. This is the floor that runs no matter what.
2. **Conservative** (first SP, young account): commit ~50–60% of baseline hourly spend. Leaves headroom for workload migration (Lambda→container, EC2→Fargate, workload deprecation). Lowest utilization risk.
3. **Aggressive** (mature workloads, stable spend): commit ~80–90% of baseline. Higher realized savings, but any workload deletion or migration to a non-eligible service (RDS, OpenSearch, MSK) becomes a sunk cost.
4. **Exclude spikes.** Spiky workloads should run on Spot, not under an SP. Including peak hours in the commitment calculation guarantees hours of under-utilization.
5. **Hourly granularity matters.** SPs apply per-hour, so a workload averaging $10/hr but spending $2/hr overnight and $18/hr during business hours is really two sizing decisions. Cost Explorer's hourly chart shows this shape.

Cost Explorer provides a built-in **Savings Plans purchase recommendation** at `Billing → Savings Plans → Recommendations`. It offers selectable 7/30/60-day lookback, per-payer or per-linked-account scope, and recommends $/hr commitments at multiple risk tiers. Start with 30-day lookback on the payer account.

## Savings Plans + Reserved Instances (Precedence)

AWS applies discounts to each hour of usage in this order:

1. **Reserved Instances** apply first to matching usage.
2. **Savings Plans** then apply to remaining eligible usage, starting with whichever plan yields the highest discount rate for that hour (EC2 Instance SP is preferred over Compute SP when both could cover the same hour).
3. **Spot pricing** is never replaced — SPs and RIs do not apply to Spot.
4. **On-demand** covers whatever remains.

Strategy implications:

- **With existing RIs**, let them run to expiration. SPs will automatically cover the usage the RIs don't hit. Don't rush to replace RIs — they're locked in anyway.
- **For new commitments**, Compute SP is almost always the right first purchase. Flexibility usually beats the 6-point EC2 Instance SP ceiling.
- **Stacking compounds.** RI + SP + Graviton migration + right-sizing all multiply in the cost math. A Compute SP applied to Graviton-migrated, right-sized instances can reach an effective ~70% reduction from un-optimized on-demand.

## Monitoring: Utilization and Coverage

Two metrics matter, both visible at `Cost Explorer → Savings Plans`:

| Metric | What it Measures | Healthy Range | Action if Outside |
|--------|------------------|---------------|-------------------|
| **Utilization %** | (SP hours used) / (SP hours purchased). Over-commit signal. | ≥ 95% | <95% means over-committed. Check if a workload was deprecated. If chronic, let the SP expire or shift workloads onto covered families. |
| **Coverage %** | (on-demand-eligible hours covered by SP) / (total on-demand-eligible hours). Under-commit signal. | 70–85% for most accounts | <70% leaves savings on the table. >95% risks over-commit at the next renewal. |

Billing settlement is retroactive, so SP benefit appears in utilization/coverage metrics with a lag of a few hours after usage occurs.

## Common Pitfalls

1. **Over-committing to peak spend.** Locks in a $/hr rate higher than the sustainable floor; every underused hour is wasted. Always size from the hourly floor, not daily or monthly averages.
2. **Buying SPs for workloads about to migrate off-service.** Moving EC2 → Lambda? Compute SP still covers you. Moving EC2 → RDS or Redshift? The SP coverage evaporates.
3. **Confusing Compute SP with EC2 Instance SP.** Despite the name, EC2 Instance SP is *less* flexible, not more. It trades flexibility for a 6-point higher ceiling.
4. **Ignoring Graviton ordering.** SPs discount the on-demand rate, and Graviton instances have a lower on-demand rate. Migrate to Graviton *before* committing — buying an SP first locks you to the bigger number.
5. **Committing "aggressive" on a young account.** Accounts under 6 months old have unstable baselines. 1-year No Upfront Compute SP at ~50% of current baseline is the safe starter commitment; revisit at month 3–6.
6. **Forgetting the 7-day return window.** Purchased SPs with hourly commitment ≤ $100 can be returned within 7 days, in the same calendar month. After that, you own it for the full term.
7. **Single-account purchasing inside an Organization.** SPs apply first to the purchasing account. Buy from the payer/management account and let consolidated billing distribute benefit across linked accounts.
8. **Right-sizing *after* buying SPs.** If you right-size after committing, the commitment is still based on the old (larger) $/hr. Right-size first, *then* size the commitment.

## Quick Actions

1. Run Cost Explorer's Savings Plans recommendation with a 30-day lookback on the payer account. Accept the "conservative" recommended 1-year No Upfront Compute SP as a starter.
2. For accounts with 3+ months of stable EC2 baseline, commit a 1-year No Upfront Compute SP at ~50% of the on-demand hourly baseline. Expected realized savings: ~15–25% of the EC2 bill.
3. Before buying any 3-year SP, verify the covered workloads will not migrate to a non-SP-eligible service (RDS, OpenSearch, MSK) within 3 years.
4. After 60 days of SP activity, check Utilization %. If it is below 90%, cancel the next planned purchase and investigate the drop before renewing.

## Cost Example

Workload: single `c5.xlarge` EC2 instance, us-east-1, Linux, 24/7 for one year.

| Pricing | $/hr | Annual | Savings vs On-Demand |
|---------|------|--------|----------------------|
| On-Demand | ~$0.17 | ~$1,489 | — |
| 1-yr Compute SP, No Upfront | ~$0.10 | ~$876 | ~41% |
| 3-yr Compute SP, All Upfront | ~$0.058 | ~$508 | ~66% |
| 3-yr EC2 Instance SP, All Upfront | ~$0.048 | ~$420 | ~72% |

*Prices as of 2026-04-21; check the AWS pricing page.*

Verify at https://aws.amazon.com/savingsplans/pricing/.

## See also

- [Right-Sizing: Cross-Service Compute Optimization](aws-cross-service-right-sizing.md) (Right-sizing)
- [ECS, EKS, and Fargate Cost Optimization Best Practices](../compute/aws-compute-containers.md) (Amazon Elastic Container Service)
- [AWS Lambda Cost Optimization Best Practices](../compute/aws-compute-lambda.md) (AWS Lambda)
