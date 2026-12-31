---
type: "ServiceGuide"
title: "Functions and Containers: AWS and Azure Side by Side"
description: "Compares AWS Lambda and Fargate with Azure Functions and Container Apps: prices, minimum billed time, idle charges and when a machine costs less."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["cross-provider", "aws", "azure", "serverless", "containers", "prices-as-of-2026-12-31"]
sources:
  - {title: "AWS Lambda pricing", resource: "https://aws.amazon.com/lambda/pricing/"}
  - {title: "AWS Fargate pricing", resource: "https://aws.amazon.com/fargate/pricing/"}
  - {title: "AWS price list for Lambda, us-east-1", resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/us-east-1/index.json"}
  - {title: "AWS price list for Amazon ECS and Fargate, us-east-1", resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonECS/current/us-east-1/index.json"}
  - {title: "AWS price list for Amazon EC2, us-east-1", resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/us-east-1/index.csv"}
  - {title: "Azure Functions pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/functions/"}
  - {title: "Azure Functions Flex Consumption plan hosting", resource: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"}
  - {title: "Azure Functions scale and hosting", resource: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale"}
  - {title: "Azure Container Apps pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/container-apps/"}
  - {title: "Billing in Azure Container Apps", resource: "https://learn.microsoft.com/en-us/azure/container-apps/billing"}
  - {title: "Dsv5 size series", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
tree_path: "comparison/functions-and-containers"
aliases: ["Functions and containers on AWS and Azure"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Functions and containers on AWS and Azure

*Prices as of 2026-12-31; check the linked providers' pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

Functions are billed by requests and by the time and memory of the code that runs. Containers are billed for the vCPU and memory of each task or replica while it exists. The prices here are for AWS us-east-1 and Azure East US, in US dollars. We take the two regions as comparable, and other regions have other prices and other differences.

## Functions

| Service | Price per million requests, $ | Price per GB-second, $ | Free requests each month | Free GB-seconds each month | Smallest billed time, ms |
|---|---|---|---|---|---|
| AWS Lambda, x86 | $0.20 | $0.0000166667 | 1,000,000 | 400,000 | 1 |
| Azure Functions, Flex Consumption on demand | $0.40 | $0.000026 | 250,000 | 100,000 | 1,000 |

- The Lambda price per GB-second shown is for the first pricing tier.
- Lambda rounds duration up to the nearest 1 ms.
- Flex Consumption bills at least 1,000 ms for each execution period, then rounds up to the nearest 100 ms.
- Flex Consumption bills the memory of the instance while it runs functions, so executions that share an instance share that time.
- Azure's older Consumption plan has its own free amounts, and Microsoft calls it legacy.

## Containers

| Service | Price per vCPU-hour, $ | Price per GB or GiB of memory per hour, $ | Smallest billed time |
|---|---|---|---|
| AWS Fargate, Linux x86 | $0.04048 | $0.004445 | per second, at least 1 minute |
| Azure Container Apps, active | $0.0864 | $0.0108 | per second |
| Azure Container Apps, idle | $0.0108 | $0.0108 | per second |

- Azure publishes these prices per second, and we multiplied them by 3,600.
- Fargate bills from the download of the container image until the task ends, busy or not.
- Container Apps bills nothing for a revision scaled to zero replicas.
- A replica at the minimum count can be billed at the idle rate, when it meets every idle condition.
- Each month, Container Apps gives 180,000 vCPU-seconds, 360,000 GiB-seconds and 2 million requests free per subscription.
- Container Apps also charges $0.40 per million requests.

## What costs money while nothing runs

| Service | Kept warm, $ per GB-second |
|---|---|
| Lambda provisioned concurrency | $0.0000041667 |
| Flex Consumption always ready baseline | $0.000004 |

Without these settings, neither Lambda nor Flex Consumption bills an idle instance.

## When an always-on machine costs less

The example compares a machine with 2 vCPUs and 8 GiB for a month of 730 hours with containers of the same size. It leaves free amounts, disks and load balancers out.

| Running all month | Price for the month |
|---|---|
| AWS m7i.large machine | $73.58 |
| AWS Fargate, 2 vCPUs and 8 GB | $85.06 |
| Azure Standard_D2s_v5 machine | $70.08 |
| Azure Container Apps, 2 vCPUs and 8 GiB, always active | $189.22 |

- On AWS, the machine costs less when the containers would run more than about 632 hours a month.
- On Azure, it costs less than active containers above about 270 hours a month.
- You then manage the machine yourself.

For functions with 512 MB of memory and 200 ms of work per request, the same machine prices equal these request counts, if the machine can carry the load:

| Way of running the functions | Requests a month that cost as much as the machine |
|---|---|
| AWS Lambda against m7i.large | about 39 million |
| Flex Consumption, one execution at a time, against D2s_v5 | about 5 million |
| Flex Consumption, 4 executions always together on an instance, against D2s_v5 | about 67 million |

Every row with 4 executions together assumes that each still takes 200 ms, as with work that mostly waits.

## A calculated example

10,000,000 requests a month, 512 MB, 200 ms each, with the free amounts applied:

| Way of running | Total for the month |
|---|---|
| AWS Lambda | $11.80 |
| Flex Consumption, one execution at a time, each billed 1,000 ms | $131.30 |
| Flex Consumption, 4 executions always together on an instance | $7.80 |

- Lambda costs less when executions are short and rarely overlap on Flex Consumption.
- Flex Consumption costs less when enough executions share each instance.

## Cost Coach

Cost Coach reads your spend on both clouds, and its savings advice covers AWS only.

## Sources

- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)
- [AWS price list for Lambda, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/us-east-1/index.json)
- [AWS price list for Amazon ECS and Fargate, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonECS/current/us-east-1/index.json)
- [AWS price list for Amazon EC2, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/us-east-1/index.csv)
- [Azure Functions pricing](https://azure.microsoft.com/en-us/pricing/details/functions/)
- [Azure Functions Flex Consumption plan hosting](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)
- [Azure Functions scale and hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
- [Azure Container Apps pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/)
- [Billing in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/billing)
- [Dsv5 size series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)

## See also

- [Commitment Discounts: AWS and Azure Side by Side](cross-provider-comparison-commitment-discounts.md) (Commitment discounts on AWS and Azure)
- [Azure Functions and Container Apps: What Runs and What Is Billed](../azure/app-hosting/azure-app-hosting-functions-and-container-apps.md) (Azure Functions)
- [AWS Lambda Cost Optimization Best Practices](../aws/compute/aws-compute-lambda.md) (AWS Lambda)
