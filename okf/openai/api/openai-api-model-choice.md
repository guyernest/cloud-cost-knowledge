---
type: "ServiceGuide"
title: "OpenAI API: Choose a Model for the Price of the Work"
description: "Helps cut an OpenAI API bill by matching the model to the work and replacing models that cost more or are ending."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "openai", "openai-api"]
sources:
  - {title: "Pricing", resource: "https://developers.openai.com/api/docs/pricing"}
  - {title: "Model selection", resource: "https://developers.openai.com/api/docs/guides/model-selection"}
  - {title: "Models", resource: "https://developers.openai.com/api/docs/models"}
  - {title: "GPT-6.2 Sol", resource: "https://developers.openai.com/api/docs/models/gpt-6.2-sol"}
  - {title: "GPT-6.1 Terra", resource: "https://developers.openai.com/api/docs/models/gpt-6.1-terra"}
  - {title: "Reasoning models", resource: "https://developers.openai.com/api/docs/guides/reasoning"}
  - {title: "Prompt caching", resource: "https://developers.openai.com/api/docs/guides/prompt-caching"}
  - {title: "Deprecations", resource: "https://developers.openai.com/api/docs/deprecations"}
  - {title: "Fast mode", resource: "https://developers.openai.com/api/docs/guides/fast-mode"}
  - {title: "Ultrafast mode", resource: "https://developers.openai.com/api/docs/guides/ultrafast-mode"}
tree_path: "api/model-choice"
aliases: ["OpenAI model choice"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** OpenAI model choice

*Prices as of 2026-12-31; check the OpenAI pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

The OpenAI API prices text models per million tokens, with separate prices for input, cached input and output. At the prices in the table below, an output token costs 5 times as much as an input token.

The table shows Standard and Batch prices in dollars per million tokens, for requests with up to 272,000 input tokens.

| Model | Input | Cached input | Output | Batch input | Batch cached input | Batch output |
|---|---|---|---|---|---|---|
| gpt-6.3-astra | $8 | $0.40 | $40 | $4 | $0.20 | $20 |
| gpt-6.2-sol | $2 | $0.10 | $10 | $1 | $0.05 | $5 |
| gpt-6.1-terra | $1 | $0.05 | $5 | $0.50 | $0.025 | $2.50 |
| gpt-6-luna | $0.10 | $0.01 | $0.50 | $0.05 | $0.005 | $0.25 |

Input that is written to the prompt cache has a price of its own, above the input price on these models.

## Which model fits which work

- For most API workflows, OpenAI's model selection guide says to start with GPT-6.2 Sol at medium reasoning effort.
- The model catalog gives another starting point: GPT-6.3 Astra if you are not sure where to start.
- The catalog names GPT-6.2 Sol to balance intelligence and cost, and GPT-6 Luna for cost-sensitive, high-volume work.
- The guide names GPT-6 Luna for small, repeatable tasks.
- The guide names GPT-6.1 Terra to interpret visual information, such as charts and screenshots.
- The guide names GPT-6.3 Astra for work such as tracing a bug across services or testing a research hypothesis with code.

## What to look at first

1. Find the model that carries most of your spend, and the requests that go to it.
2. Look for models with a shutdown date. `gpt-4o`, `gpt-4o-mini`, `gpt-4.1` and `gpt-4.1-mini` shut down on Jan 14, 2027, and OpenAI recommends `gpt-6-luna` instead.
3. `gpt-5.1` shuts down on Apr 1, 2027, with `gpt-6.2-sol` as the recommended replacement.
4. Look for a model that costs more than a newer one. At Standard prices, `gpt-6-astra` costs $10 for input and $50 for output, while `gpt-6.3-astra` costs $8 and $40.
5. At Standard prices, `gpt-5.6-sol` costs $5 for input and $30 for output, while `gpt-6.2-sol` costs $2 and $10.
6. Try lower reasoning effort where your model supports it: lower effort favors lower token usage, and higher effort favors quality.

## How to try a smaller model safely

1. Take real tasks from your own work and write down what a good result is for each.
2. Run the same inputs on your current model and on the smaller one.
3. Compare quality, latency and cost per successful task, and count the usage from retries and corrections.
4. Keep the lightest setting that meets your quality bar.
5. Check the model page for the tools and reasoning effort values that you use.

## What a longer prompt changes

- On models with long-context prices, a request above 272,000 input tokens, cached input included, pays them for all its input and output tokens.
- For the four models above, input and cache prices then double, and output costs 1.5 times as much.

## A calculated example

The example assumes:

- 1,000,000 requests in a month
- 800 input tokens and 300 output tokens for each request, reasoning tokens included
- Standard processing
- the same token counts on all four models, which real models do not promise

A prompt of 800 tokens is below the 1,024-token caching minimum, so nothing in this example is cached.

| Model | Input for the month | Output for the month | Total for the month |
|---|---|---|---|
| gpt-6.3-astra | $6,400 | $12,000 | $18,400 |
| gpt-6.2-sol | $1,600 | $3,000 | $4,600 |
| gpt-6.1-terra | $800 | $1,500 | $2,300 |
| gpt-6-luna | $80 | $150 | $230 |

## Where these prices do not apply

- OpenAI models on Amazon Bedrock, Google Cloud Vertex AI and Microsoft Azure are billed through those services.
- Regional processing, for data residency, adds 10% for models released on or after March 5, 2026.
- Fast and Ultrafast processing cost more per token.

## When not to move to a smaller model

- Stay when nobody can check the output and a wrong answer costs more than the tokens you save.
- Stay when the smaller model fails often, because retries and corrections are usage too.

## Cost Coach

Cost Coach can't read OpenAI spend.

## Sources

- [Pricing](https://developers.openai.com/api/docs/pricing)
- [Model selection](https://developers.openai.com/api/docs/guides/model-selection)
- [Models](https://developers.openai.com/api/docs/models)
- [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
- [GPT-6.1 Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra)
- [Reasoning models](https://developers.openai.com/api/docs/guides/reasoning)
- [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Deprecations](https://developers.openai.com/api/docs/deprecations)
- [Fast mode](https://developers.openai.com/api/docs/guides/fast-mode)
- [Ultrafast mode](https://developers.openai.com/api/docs/guides/ultrafast-mode)

## See also

- [OpenAI API: Prompt Caching](openai-api-prompt-caching.md) (OpenAI prompt caching)
- [OpenAI API: Tracking Spend](openai-api-tracking-spend.md) (OpenAI spend tracking)
