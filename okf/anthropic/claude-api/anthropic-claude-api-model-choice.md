---
type: "ServiceGuide"
title: "Claude API: Choose a Model for the Price of the Work"
description: "Helps cut a Claude API bill by matching the model to the work and testing a smaller model safely."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "anthropic", "claude-api"]
sources:
  - {title: "Pricing", resource: "https://platform.claude.com/docs/en/about-claude/pricing"}
  - {title: "Models overview", resource: "https://platform.claude.com/docs/en/models/overview"}
  - {title: "Optimizing for cost and intelligence", resource: "https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence"}
  - {title: "Effort", resource: "https://platform.claude.com/docs/en/build-with-claude/effort"}
tree_path: "claude-api/model-choice"
aliases: ["Claude model choice"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Claude model choice

*Prices as of 2026-12-31; check the Anthropic pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

The Claude API bills input tokens and output tokens at the prices of the model that serves the request. On every model in the table below, an output token costs 5 times as much as an input token.

The prices are in US dollars per million tokens on the Claude API, for the four latest models.

| Model | Input | 5-minute cache write | 1-hour cache write | Cache hit | Output | Batch input | Batch output |
|---|---|---|---|---|---|---|---|
| Claude Fable 5.2 | $8 | $10 | $16 | $0.20 | $40 | $4 | $20 |
| Claude Opus 5.6 | $4 | $5 | $8 | $0.20 | $20 | $2 | $10 |
| Claude Sonnet 5.6 | $2 | $2.50 | $4 | $0.10 | $10 | $1 | $5 |
| Claude Haiku 5.5 (for prompts up to 100,000 tokens) | $0.10 | $0.125 | $0.20 | $0.01 | $0.50 | $0.05 | $0.25 |
| Claude Haiku 5.5 (for prompts over 100,000 tokens) | $0.50 | $0.625 | $1 | $0.05 | $2.50 | $0.25 | $1.25 |

## Which model fits which work

- Claude Haiku 5.5 suits high-volume, latency-sensitive work with outputs you can check, such as classification, extraction and routing.
- Anthropic describes Claude Sonnet 5.6 as the best combination of speed and intelligence.
- If you are unsure, Anthropic advises to start with Claude Opus 5.6 for most workloads.
- Claude Fable 5.2 is for demanding reasoning and long-horizon agent work, or for tasks where your tests on Claude Opus 5.6 at higher effort still fall short.
- With zero data retention, check the data retention requirements before you choose Claude Opus 5.6 or Claude Fable 5.2.

## What to look at first

1. Find the model that carries most of your spend, and the requests that go to it.
2. Look for older models in your bill. Claude Opus 5 costs $5 for input and $25 for output. Claude Sonnet 4.6 costs $3 for input and $15 for output.
3. Do not compare old and new models by the token price alone. Claude 4.7 and later models make about 30% more tokens from the same text than earlier ones, and the exact figure depends on the content.
4. When quality is fine and the cost is too high, try lower effort on your current model, if it has the effort setting.

## How to try a smaller model safely

1. Take a few real tasks from your logs, weighted like your traffic, and write an outcome check for each.
2. Run your current model and the smaller one on them, at more than one effort level.
3. Compare the cost per completed task, not per token, because failed attempts are billed too.
4. Read the migration guide first, because changing only the model ID can cause errors.
5. Run the winner in shadow on a slice of live traffic before you switch.

## A calculated example

The example assumes:

- 1,000,000 requests in a month
- 2,000 input tokens and 300 output tokens for each request
- no caching and no batch
- the same token counts on all three models, which real models do not promise

| Model | Input for the month | Output for the month | Total for the month |
|---|---|---|---|
| Claude Haiku 5.5 | $200 | $150 | $350 |
| Claude Sonnet 5.6 | $4,000 | $3,000 | $7,000 |
| Claude Opus 5.6 | $8,000 | $6,000 | $14,000 |

## What a longer prompt changes

- Claude Haiku 5.5 is priced by prompt length: a request with a prompt over 100,000 tokens pays the higher prices.
- Over that length, every token of the request costs 5 times as much, output included.
- The prompt length counts all input tokens, including cache reads and cache writes.
- Each request is priced on its own.
- Claude Fable 5.2, Claude Opus 5.6 and Claude Sonnet 5.6 include the full 1M token context window at standard prices.

## Where this table does not apply

- Amazon Bedrock, and Google Cloud when Google manages the service, have their own price lists.
- US-only inference multiplies the token prices of Claude 4.6 and later models by 1.1.
- Fast mode has higher prices of its own.

## When not to move to a smaller model

- Stay when nobody can check the output and a wrong answer costs more than the tokens you save.
- Stay when the smaller model fails often: a failed task still bills its tokens, and so does the retry.
- Price a stronger model at lower effort too, before you settle on the smaller one.

## Sources

- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Models overview](https://platform.claude.com/docs/en/models/overview)
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- [Effort](https://platform.claude.com/docs/en/build-with-claude/effort)

## See also
- [Claude API: Prompt Caching](anthropic-claude-api-prompt-caching.md) (Claude prompt caching)
