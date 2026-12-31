---
type: "ServiceGuide"
title: "OpenAI API: Output and Reasoning Tokens"
description: "Helps cut an OpenAI API bill by controlling reasoning tokens, output length and tool fees."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "openai", "openai-api"]
sources:
  - {title: "Reasoning models", resource: "https://developers.openai.com/api/docs/guides/reasoning"}
  - {title: "Pricing", resource: "https://developers.openai.com/api/docs/pricing"}
  - {title: "GPT-6.1 Terra", resource: "https://developers.openai.com/api/docs/models/gpt-6.1-terra"}
  - {title: "GPT-6.2 Sol", resource: "https://developers.openai.com/api/docs/models/gpt-6.2-sol"}
  - {title: "Cost optimization", resource: "https://developers.openai.com/api/docs/guides/cost-optimization"}
  - {title: "Prompt caching", resource: "https://developers.openai.com/api/docs/guides/prompt-caching"}
tree_path: "api/output-and-reasoning"
aliases: ["OpenAI reasoning tokens"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** OpenAI reasoning tokens

*Prices as of 2026-12-31; check the OpenAI pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

Reasoning models use reasoning tokens before they answer. You do not see them in the API, but they are billed as output tokens and take space in the context window. Depending on the problem, a model may generate from a few hundred to tens of thousands of reasoning tokens.

The prices are Standard prices in dollars per million tokens, for requests with up to 272,000 input tokens.

| Model | Input | Output |
|---|---|---|
| gpt-6.3-astra | $8 | $40 |
| gpt-6.2-sol | $2 | $10 |
| gpt-6.1-terra | $1 | $5 |
| gpt-6-luna | $0.10 | $0.50 |

For these four models, a request above 272,000 input tokens pays 1.5 times the output price for the whole request.

## What to look at first

Each response of the Responses API reports its reasoning tokens in `output_tokens_details`, under `reasoning_tokens`. Compare that number with the output you actually read.

## Reasoning effort

The `reasoning.effort` setting guides how much a model thinks.

- The values are `none`, `minimal`, `low`, `medium`, `high`, `xhigh` and `max`, and each model supports only some of them.
- Lower effort favors speed and lower token usage, and higher effort favors quality.
- GPT-6.3 Astra, GPT-6.1 Terra and GPT-6 Luna default to `medium`.
- GPT-6.3 Astra, GPT-6 Astra, GPT-6.1 Sol, GPT-6.2 Astra and GPT-6.2 Sol do not accept `none`.
- Pro mode, on models that support it, does more model work, and those tokens are billed at the standard token rates of the model, so usage and cost rise.

## Limit the output

- In the Responses API, `max_output_tokens` limits all generated tokens, reasoning tokens included.
- A response that reaches the limit is incomplete, possibly before any visible output, and you still pay for the input and the reasoning.
- When you start with these models, OpenAI recommends reserving at least 25,000 tokens for reasoning and output.

## Tools with their own fees

| Tool | Fee |
|---|---|
| Web search | $10 per 1k calls, plus search content tokens at model rates |
| File search, tool call in the Responses API | $2.50 per 1k calls |
| File search, storage | $0.10 per GB per day, with 1 GB free |
| Hosted Shell and Code Interpreter container, 1 GB | $0.03 per 20-minute session per container |

- Eligible container sessions are billed by the minute, with a minimum of 5 minutes for each session.
- Tokens that built-in tools use are billed at the per-token rates of your model, except the search content tokens of the preview web search tool on models without reasoning.
- The preview web search tool for models without reasoning costs $25 per 1k calls, and its search content tokens are free.

## What to change

1. Ask for shorter output where length is not needed.
2. Test lower effort on real tasks and keep it where the results stay good.
3. Use tool search with `defer_loading` so that early requests of a multi-turn thread carry fewer tool definitions.
4. Set `max_output_tokens` with room for reasoning.

## A calculated example

The example assumes:

- `gpt-6.2-sol` with Standard processing
- 100,000 requests in a month
- 500 input tokens and 200 visible output tokens for each request
- 800 reasoning tokens for each request now, and 200 at a lower effort, which your own tests would have to show

A prompt of 500 tokens is below the 1,024-token caching minimum, so nothing is cached.

| Case | Input for the month | Output for the month | Total for the month |
|---|---|---|---|
| 800 reasoning tokens | $100 | $1,000 | $1,100 |
| 200 reasoning tokens | $100 | $400 | $500 |

## When not to lower effort

- Hard reasoning, complex debugging and deep planning are what OpenAI names `high` effort for.
- Stay when lower effort gives answers that you have to redo.

## Cost Coach

Cost Coach can't read OpenAI spend.

## Sources

- [Reasoning models](https://developers.openai.com/api/docs/guides/reasoning)
- [Pricing](https://developers.openai.com/api/docs/pricing)
- [GPT-6.1 Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra)
- [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
- [Cost optimization](https://developers.openai.com/api/docs/guides/cost-optimization)
- [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)

## See also

- [OpenAI API: Choose a Model for the Price of the Work](openai-api-model-choice.md) (OpenAI model choice)
- [OpenAI API: Tracking Spend](openai-api-tracking-spend.md) (OpenAI spend tracking)
