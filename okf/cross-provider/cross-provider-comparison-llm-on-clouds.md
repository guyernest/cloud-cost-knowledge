---
type: "ServiceGuide"
title: "LLM Models on Amazon Bedrock and Azure: Where to Buy"
description: "Compares buying Claude and OpenAI models from their makers, on Amazon Bedrock and on Azure: price, bill and discounts."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["cross-provider", "anthropic", "openai", "aws", "azure", "prices-as-of-2026-12-31"]
sources:
  - {title: "Claude pricing", resource: "https://platform.claude.com/docs/en/about-claude/pricing"}
  - {title: "Claude Platform on AWS", resource: "https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws"}
  - {title: "Claude in Microsoft Foundry", resource: "https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry"}
  - {title: "OpenAI pricing", resource: "https://developers.openai.com/api/docs/pricing"}
  - {title: "Amazon Bedrock pricing", resource: "https://aws.amazon.com/bedrock/pricing/"}
  - {title: "AWS price list for Bedrock models, us-east-1", resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockFoundationModels/current/us-east-1/index.json"}
  - {title: "Bedrock model card for Claude Sonnet 5.6", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-6.html"}
  - {title: "Bedrock model card for Claude Opus 5.6", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html"}
  - {title: "Bedrock model card for Claude Haiku 5.5", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html"}
  - {title: "Bedrock model card for GPT-6.2 Sol", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-2-sol.html"}
  - {title: "AWS Savings Plans types", resource: "https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html"}
  - {title: "Azure OpenAI pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/azure-openai/"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
  - {title: "Claude models in Microsoft Foundry", resource: "https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude"}
  - {title: "Azure consumption commitment and Marketplace", resource: "https://learn.microsoft.com/en-us/marketplace/azure-consumption-commitment-benefit"}
tree_path: "comparison/llm-on-clouds"
aliases: ["LLM models on Amazon Bedrock and Azure"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** LLM models on Amazon Bedrock and Azure

*Prices as of 2026-12-31; check the linked providers' pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

You can buy Claude and OpenAI models from their makers, on Amazon Bedrock or on Microsoft Azure. What you pay depends on where requests may run, on the bill the charges land on, and on the discounts that bill carries.

## Price by where you buy

The prices are in US dollars per million tokens, written as input / output, for short prompts at standard processing.

| Where you buy | Where requests run | Claude Sonnet 5.6, input / output $ per 1M tokens | gpt-6.2-sol, input / output $ per 1M tokens |
|---|---|---|---|
| The maker's own API | global | $2 / $10 | $2 / $10 |
| The maker's own API | US only on Claude, a region on OpenAI | $2.20 / $11 | $2.20 / $11 |
| Amazon Bedrock | global | $2 / $10 | $2 / $10 |
| Amazon Bedrock | US geography | $2.20 / $11 | $2.20 / $11 |
| Microsoft Azure | global | $2 / $10 | $2 / $10 |
| Microsoft Azure | US data zone | $2.20 / $11 | $2.20 / $11 |

- With global routing, these two models list the same prices at all three sellers.
- Keeping requests in a geography adds 10% at each of them.
- Claude Opus 5.6 lists $4 and $20 with global routing on Bedrock, and $4.40 and $22 in the US geography.
- Claude Opus 5.6 runs only on Anthropic's own hosting in Microsoft Foundry, so it has no US data zone there.

## What one bill means

- Claude Sonnet 5.6, Claude Opus 5.6 and Claude Haiku 5.5 on Bedrock are third-party models billed through AWS Marketplace.
- Their charges appear in AWS Cost Explorer under the model provider, not under Amazon Bedrock, so look for them there.
- AWS lists GPT-6.2 Sol on Bedrock as AWS Marketplace usage too.
- Claude Platform on AWS is Anthropic's own service with AWS billing. It charges in Claude Consumption Units, 100 units for $1, and Cost Explorer shows one aggregated line.
- Claude in Microsoft Foundry bills through the Azure Marketplace, as a single line of the same units on your Azure bill.

## Discounts and commitments

- AWS Savings Plans come in four types, for compute, EC2 instances, databases and SageMaker AI. None of them is a plan for Bedrock tokens.
- The Bedrock model cards of these models mark the Reserved tier as not offered.
- Anthropic states that AWS commitment retirement stays the same when you move from Bedrock to Claude Platform on AWS.
- Negotiated discounts and private offers do not transfer automatically between those two.
- An Azure consumption commitment counts Marketplace purchases only when the offer is eligible: look for the "Azure benefit eligible" badge and buy through the Azure portal.
- Claude in Microsoft Foundry does not run on sponsored subscriptions that only use Azure credits, and a card on file is charged instead of the credits.
- Azure sells provisioned throughput for GPT-6.2 Sol with monthly and annual reservations.

## A calculated example

The example assumes 100,000,000 input tokens and 15,000,000 output tokens in a month on Claude Sonnet 5.6, in short prompts, with no caching and no batch.

| Where requests run | Total for the month in $, at the maker, on Bedrock or on Azure |
|---|---|
| global | $350 |
| kept in a geography | $385 |

gpt-6.2-sol gives the same totals for the same token counts.

## Where the spend shows up in Cost Coach

- Claude and OpenAI models on Bedrock show as part of your AWS spend.
- Claude Platform on AWS shows in your AWS spend too.
- The Claude API shows as Claude API.
- The OpenAI API does not show, because Cost Coach can't read OpenAI spend.
- Models on Azure, including Claude in Microsoft Foundry, show in your Azure spend.

## When not to move

- Do not move for the list price of these two models, because with the same routing it does not differ.
- Do not move before you check that the features you use exist there, such as batch and your cache lifetime.
- Do not give up a discount you already have without asking what replaces it.

## Sources

- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws)
- [Claude in Microsoft Foundry](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry)
- [OpenAI pricing](https://developers.openai.com/api/docs/pricing)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)
- [AWS price list for Bedrock models, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockFoundationModels/current/us-east-1/index.json)
- [Bedrock model card for Claude Sonnet 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-6.html)
- [Bedrock model card for Claude Opus 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html)
- [Bedrock model card for Claude Haiku 5.5](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html)
- [Bedrock model card for GPT-6.2 Sol](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-2-sol.html)
- [AWS Savings Plans types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html)
- [Azure OpenAI pricing](https://azure.microsoft.com/en-us/pricing/details/azure-openai/)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)
- [Claude models in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude)
- [Azure consumption commitment and Marketplace](https://learn.microsoft.com/en-us/marketplace/azure-consumption-commitment-benefit)

## See also

- [LLM Models and Prices: Claude and OpenAI Side by Side](cross-provider-comparison-llm-models-and-price.md) (LLM models and price across providers)
- [LLM Caching and Batch: The Rules Side by Side](cross-provider-comparison-llm-caching-and-batch.md) (LLM caching and batch across providers)
