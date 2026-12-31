---
type: "ServiceGuide"
title: "LLM Models and Prices: Claude and OpenAI Side by Side"
description: "Compares Claude and OpenAI token prices by tier and shows the conditions under which each side costs less."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["cross-provider", "anthropic", "openai", "prices-as-of-2026-12-31"]
sources:
  - {title: "Claude pricing", resource: "https://platform.claude.com/docs/en/about-claude/pricing"}
  - {title: "Claude models overview", resource: "https://platform.claude.com/docs/en/models/overview"}
  - {title: "OpenAI pricing", resource: "https://developers.openai.com/api/docs/pricing"}
  - {title: "OpenAI model selection", resource: "https://developers.openai.com/api/docs/guides/model-selection"}
  - {title: "OpenAI prompt caching", resource: "https://developers.openai.com/api/docs/guides/prompt-caching"}
tree_path: "comparison/llm-models-and-price"
aliases: ["LLM models and price across providers"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** LLM models and price across providers

*Prices as of 2026-12-31; check the linked providers' pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

The Claude API and the OpenAI API price text models per million tokens, with separate prices for input and output.

## Tiers side by side

The tiers below are our grouping, and neither maker publishes such a pairing. The prices are in US dollars per million tokens on the makers' own APIs at standard processing. They apply to prompts up to 100,000 tokens for Claude Haiku 5.5, and up to 272,000 input tokens for the OpenAI models.

| Tier | Claude model | Claude input, $ per 1M tokens | Claude output, $ per 1M tokens | OpenAI model | OpenAI input, $ per 1M tokens | OpenAI output, $ per 1M tokens |
|---|---|---|---|---|---|---|
| Small | Claude Haiku 5.5 | $0.10 | $0.50 | gpt-6-luna | $0.10 | $0.50 |
| Middle | Claude Sonnet 5.6 | $2 | $10 | gpt-6.2-sol | $2 | $10 |
| Large | Claude Opus 5.6 | $4 | $20 | gpt-6.3-astra | $8 | $40 |

Claude Fable 5.2 lists $8 for input and $40 for output, the same as gpt-6.3-astra. gpt-6.1-terra lists $1 for input and $5 for output, between the small and the middle tier.

## What each maker says its models are for

- Anthropic names Claude Haiku 5.5 for high-volume, latency-sensitive tasks, and Claude Sonnet 5.6 as the best combination of speed and intelligence.
- If you are unsure, Anthropic advises to start with Claude Opus 5.6 for most workloads.
- OpenAI names GPT-6 Luna for small, repeatable tasks.
- For most API workflows, OpenAI advises to start with GPT-6.2 Sol at medium reasoning effort.

## Where each side costs less

- Up to 100,000 prompt tokens, Claude Haiku 5.5 and gpt-6-luna list the same input and output prices.
- From there to 272,000 input tokens, gpt-6-luna costs less per token, because only Claude Haiku 5.5 has moved to its higher price.
- Up to 272,000 input tokens, Claude Sonnet 5.6 and gpt-6.2-sol list the same input and output prices.
- Above 272,000 input tokens, Claude Sonnet 5.6 costs less per token.
- Claude Opus 5.6 lists half the token prices of gpt-6.3-astra. It costs less while the same completed task needs less than twice as many tokens on it.
- Token counts differ between models, so compare the cost per completed task on your own work.

## What a long prompt changes

| Model | Higher prices start above, input tokens | Input above that, $ per 1M tokens | Output above that, $ per 1M tokens |
|---|---|---|---|
| Claude Haiku 5.5 | 100,000 | $0.50 | $2.50 |
| gpt-6-luna | 272,000 | $0.20 | $0.75 |
| gpt-6.2-sol | 272,000 | $4 | $15 |
| gpt-6.3-astra | 272,000 | $16 | $60 |

The higher prices apply to the whole request. Claude Fable 5.2, Claude Opus 5.6 and Claude Sonnet 5.6 include the full 1M token context window at standard prices.

## A calculated example

The example assumes:

- 1,000,000 requests in a month
- 2,000 input tokens and 300 output tokens for each request
- no caching and no batch, which on OpenAI means explicit caching mode with no breakpoint
- the same token counts on every model, which real models do not promise

| Tier | Claude, total for the month in $ | OpenAI, total for the month in $ |
|---|---|---|
| Small | $350 | $350 |
| Middle | $7,000 | $7,000 |
| Large | $14,000 | $28,000 |

Long prompts change the order:

- With 150,000 input tokens and 1,000 output tokens for each of 1,000 requests, Claude Haiku 5.5 costs $77.50 and gpt-6-luna $15.50.
- With 300,000 input tokens and 1,000 output tokens for each of 1,000 requests, Claude Sonnet 5.6 costs $610 and gpt-6.2-sol $1,215.

## Where the spend shows up in Cost Coach

- Claude API spend shows as Claude API.
- OpenAI API spend does not show, because Cost Coach can't read OpenAI spend.
- Models on Amazon Bedrock show as part of AWS, and models on Azure as part of Azure.

## When not to decide by price

- Do not change makers for a list price while you have not measured quality on your own tasks.
- Do not count on equal token counts: measure them on your own prompts first.

## Sources

- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude models overview](https://platform.claude.com/docs/en/models/overview)
- [OpenAI pricing](https://developers.openai.com/api/docs/pricing)
- [OpenAI model selection](https://developers.openai.com/api/docs/guides/model-selection)
- [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)

## See also

- [LLM Models on Amazon Bedrock and Azure: Where to Buy](cross-provider-comparison-llm-on-clouds.md) (LLM models on Amazon Bedrock and Azure)
- [LLM Caching and Batch: The Rules Side by Side](cross-provider-comparison-llm-caching-and-batch.md) (LLM caching and batch across providers)
