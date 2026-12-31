---
type: "ServiceGuide"
title: "LLM Caching and Batch: The Rules Side by Side"
description: "Compares prompt caching and batch rules for Claude and OpenAI models at their makers, on Amazon Bedrock and on Azure."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["cross-provider", "anthropic", "openai", "aws", "azure", "prices-as-of-2026-12-31"]
sources:
  - {title: "Claude pricing", resource: "https://platform.claude.com/docs/en/about-claude/pricing"}
  - {title: "Claude models overview", resource: "https://platform.claude.com/docs/en/models/overview"}
  - {title: "Claude prompt caching", resource: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"}
  - {title: "Claude batch processing", resource: "https://platform.claude.com/docs/en/build-with-claude/batch-processing"}
  - {title: "Claude Platform on AWS", resource: "https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws"}
  - {title: "Claude in Microsoft Foundry", resource: "https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry"}
  - {title: "Claude in Amazon Bedrock", resource: "https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock"}
  - {title: "OpenAI pricing", resource: "https://developers.openai.com/api/docs/pricing"}
  - {title: "OpenAI prompt caching", resource: "https://developers.openai.com/api/docs/guides/prompt-caching"}
  - {title: "OpenAI batch", resource: "https://developers.openai.com/api/docs/guides/batch"}
  - {title: "Amazon Bedrock pricing", resource: "https://aws.amazon.com/bedrock/pricing/"}
  - {title: "AWS price list for Bedrock models, us-east-1", resource: "https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockFoundationModels/current/us-east-1/index.json"}
  - {title: "Amazon Bedrock prompt caching", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html"}
  - {title: "Amazon Bedrock batch inference", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/batch-inference.html"}
  - {title: "Bedrock model card for Claude Sonnet 5.6", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-6.html"}
  - {title: "Bedrock model card for Claude Opus 5.6", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html"}
  - {title: "Bedrock model card for Claude Haiku 5.5", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html"}
  - {title: "Bedrock model card for Claude Fable 5.2", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-fable-5-2.html"}
  - {title: "Bedrock model card for GPT-6.2 Sol", resource: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-2-sol.html"}
  - {title: "Azure prompt caching", resource: "https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching"}
  - {title: "Azure OpenAI Batch API", resource: "https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/batch"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
tree_path: "comparison/llm-caching-and-batch"
aliases: ["LLM caching and batch across providers"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** LLM caching and batch across providers

*Prices as of 2026-12-31; check the linked providers' pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

Prompt caching lowers the price of a prompt start that you send again. Batch processing lowers the price of work that can wait. The rules differ by model and by where you call it.

## Caching rules

| Where you call the model | Shortest cacheable prompt, tokens | Cache lifetime | Write price, times the input price |
|---|---|---|---|
| Claude API, current models | 512 | 5 minutes or 1 hour | 1.25, or 2 for 1 hour |
| Claude on Amazon Bedrock | 512 | 5 minutes or 1 hour | 1.25, or 2 for 1 hour |
| OpenAI API, GPT-5.6 and later | 1,024 | at least 30 minutes, or 12 hours in the Responses API | 1.25, or 2.5 for 12 hours |
| GPT-6.2 Sol on Amazon Bedrock | 1,024 | 30 minutes only | 1.25 |
| GPT-6.2 Sol on Azure | 1,024 | 30 minutes, or 12 hours on supported deployments | 1.25, or 2.5 for 12 hours |

- Current Claude models here means Claude Fable 5.2, Claude Opus 5.6, Claude Sonnet 5.6 and Claude Haiku 5.5.
- On the Claude API and on Bedrock, each use of a cached entry restarts its lifetime.
- OpenAI may keep an entry longer than the lifetime you ask for.

## What a cache hit costs

| Model, at its maker | Cache hit, $ per 1M tokens | Cache hit, times the input price |
|---|---|---|
| Claude Fable 5.2 | $0.20 | 0.025 |
| Claude Opus 5.6 | $0.20 | 0.05 |
| Claude Sonnet 5.6 | $0.10 | 0.05 |
| Claude Haiku 5.5, up to 100,000 tokens | $0.01 | 0.1 |
| gpt-6.3-astra | $0.40 | 0.05 |
| gpt-6.2-sol | $0.10 | 0.05 |
| gpt-6-luna | $0.01 | 0.1 |

With global routing on Bedrock, Claude Sonnet 5.6, Claude Opus 5.6 and GPT-6.2 Sol list the same hit prices as at their makers.

## Batch rules

| Where you call the model | Batch discount | Completion time | Prompt caching with batch |
|---|---|---|---|
| Claude API | 50% | most within 1 hour, expires after 24 hours | yes, with hits on a best-effort basis |
| OpenAI API | 50% | 24-hour window, then expires | yes, cached input has a batch price |
| Claude Sonnet 5.6 and Opus 5.6 on Amazon Bedrock | 50% | no time given on the batch page | no |
| Azure global batch | 50% | targets 24 hours, longer jobs do not expire | check for your model |

## Where Bedrock and Azure differ from the makers

- On the Claude API, all active models support batch. On Bedrock, Claude Fable 5.2 and Claude Haiku 5.5 do not.
- The Message Batches API is not available in Claude in Microsoft Foundry or on Bedrock's Messages endpoint for Claude.
- Claude Platform on AWS does support batch processing.
- AWS's price list shows no batch price for GPT-6.2 Sol.
- Azure's table of models for global batch names no GPT-6 model.

## A calculated example

The example assumes, on Claude Sonnet 5.6:

- 100,000 requests in a month
- each with the same 10,000-token start, 1,000 new input tokens and 500 output tokens
- 1,000 cache writes in the month, and every other request reads the cached start

| How the requests run | Total for the month in $ |
|---|---|
| No caching, no batch | $2,700 |
| Caching with the 5-minute lifetime | $824 |
| Batch without caching | $1,350 |

gpt-6.2-sol lists the same input, output, write and hit prices, so with these counts its totals are the same. Its cache lifetime is longer, which changes how many writes you need.

## When not to use them

- A 5-minute write on the Claude API pays for itself after one read, and a 1-hour write after two. Do not pay for a write that nothing reads in time.
- Do not send work a person is waiting for to a batch.
- On Bedrock, do not plan on caching and batch together.

## Sources

- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude models overview](https://platform.claude.com/docs/en/models/overview)
- [Claude prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Claude batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws)
- [Claude in Microsoft Foundry](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry)
- [Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock)
- [OpenAI pricing](https://developers.openai.com/api/docs/pricing)
- [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [OpenAI batch](https://developers.openai.com/api/docs/guides/batch)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)
- [AWS price list for Bedrock models, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockFoundationModels/current/us-east-1/index.json)
- [Amazon Bedrock prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html)
- [Amazon Bedrock batch inference](https://docs.aws.amazon.com/bedrock/latest/userguide/batch-inference.html)
- [Bedrock model card for Claude Sonnet 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-6.html)
- [Bedrock model card for Claude Opus 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html)
- [Bedrock model card for Claude Haiku 5.5](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html)
- [Bedrock model card for Claude Fable 5.2](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-fable-5-2.html)
- [Bedrock model card for GPT-6.2 Sol](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-2-sol.html)
- [Azure prompt caching](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching)
- [Azure OpenAI Batch API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/batch)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)

## See also

- [LLM Models and Prices: Claude and OpenAI Side by Side](cross-provider-comparison-llm-models-and-price.md) (LLM models and price across providers)
- [LLM Models on Amazon Bedrock and Azure: Where to Buy](cross-provider-comparison-llm-on-clouds.md) (LLM models on Amazon Bedrock and Azure)
