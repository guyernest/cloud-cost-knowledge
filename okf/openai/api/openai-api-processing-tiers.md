---
type: "ServiceGuide"
title: "OpenAI API: Processing Tiers"
description: "Helps choose between Standard, faster and cheaper processing in the OpenAI API, and shows what is ending."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "openai", "openai-api"]
sources:
  - {title: "Pricing", resource: "https://developers.openai.com/api/docs/pricing"}
  - {title: "Fast mode", resource: "https://developers.openai.com/api/docs/guides/fast-mode"}
  - {title: "Ultrafast mode", resource: "https://developers.openai.com/api/docs/guides/ultrafast-mode"}
  - {title: "Flex processing", resource: "https://developers.openai.com/api/docs/guides/flex-processing"}
  - {title: "Background mode", resource: "https://developers.openai.com/api/docs/guides/background"}
  - {title: "GPT-6.2 Sol", resource: "https://developers.openai.com/api/docs/models/gpt-6.2-sol"}
  - {title: "Batch API", resource: "https://developers.openai.com/api/docs/guides/batch"}
  - {title: "Prompt caching", resource: "https://developers.openai.com/api/docs/guides/prompt-caching"}
  - {title: "Deprecations", resource: "https://developers.openai.com/api/docs/deprecations"}
tree_path: "api/processing-tiers"
aliases: ["OpenAI processing tiers"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** OpenAI processing tiers

*Prices as of 2026-12-31; check the OpenAI pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

The same model costs different amounts per token on different processing tiers. For Standard, Fast, Ultrafast and Flex, a request chooses its tier with `service_tier`, and a request that names no tier uses the tier set for the project.

The prices are in dollars per million tokens, for requests with up to 272,000 input tokens.

| Model | Standard input | Standard output | Fast input | Fast output | Batch input | Batch output |
|---|---|---|---|---|---|---|
| gpt-6.3-astra | $8 | $40 | $16 | $80 | $4 | $20 |
| gpt-6.2-sol | $2 | $10 | $4 | $20 | $1 | $5 |
| gpt-6.1-terra | $1 | $5 | $2 | $10 | $0.50 | $2.50 |
| gpt-6-luna | $0.10 | $0.50 | $0.20 | $1 | $0.05 | $0.25 |

## What each tier gives you

- Standard is the normal tier, and the other tiers are priced against it.
- Fast mode can reduce latency for user-facing applications with steady traffic, at a higher price per token. Speed gains vary by model and by the length of input and output.
- Fast mode was called Priority processing before July 30, 2026, and `priority` and `fast` have the same effect on supported models.
- When traffic rises too fast, some Fast requests may be served at Standard speed and charged at Standard rates.
- Ultrafast is the fastest tier, for GPT-6.2 Astra, GPT-6.2 Sol, GPT-6 Astra and GPT-6.1 Sol.
- For GPT-6.2 Astra and GPT-6.2 Sol, Ultrafast costs 3 times the Standard rate through February 28, 2027, and 6 times from March 1, 2027 (Pacific time).
- The Batch API takes work that can wait up to 24 hours.
- In the Responses API, a background request with a `2h` window gets model token rates 30% below Standard, and one with an `8h` window 40% below.
- The discounted windows are in public beta on GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna, and they require Standard processing.
- A window is a target: the API targets completion within it after it accepts the request.

## What is ending

- Flex processing, a slower tier at Batch rates, is being wound down. Do not build new work on it.
- OpenAI will not add Flex to future models. GPT-6.3 Astra, GPT-6.2 Astra and GPT-6.2 Sol do not support it.
- OpenAI has not yet announced the date on which Flex retires.
- Fast mode with EU data residency for GPT-5.2, GPT-5.4 and GPT-5.4 mini is deprecated and shuts down on Jan 11, 2027.

## What to look at first

1. In the usage dashboard, group by service tier to see which requests run on which tier.
2. Check the service tier of each project. When it is set to Fast, requests that name no tier use Fast mode.

## What to change

1. Keep Fast mode for requests where somebody is waiting, and compare both tiers on the same model first.
2. Do not run large extract, transform and load jobs or batch jobs in Fast mode.
3. Move work that can wait to the Batch API or to a discounted background window.
4. Before you rely on Flex, plan where that work goes instead.

## A calculated example

The example assumes:

- `gpt-6.2-sol`, with 100,000,000 input tokens and 20,000,000 output tokens in a month
- each request below the caching minimum, so nothing is cached
- every request can use every tier in the table, which depends on your work

| Tier | Cost for the month |
|---|---|
| Standard | $400 |
| Fast | $800 |
| Batch | $200 |
| Background, 2-hour window | $280 |
| Background, 8-hour window | $240 |

## When not to pay less

- Somebody is waiting: a batch or a discounted window trades time for price.
- Background mode stores response data temporarily, also when you use zero data retention, so check your data rules.

## Cost Coach

Cost Coach can't read OpenAI spend.

## Sources

- [Pricing](https://developers.openai.com/api/docs/pricing)
- [Fast mode](https://developers.openai.com/api/docs/guides/fast-mode)
- [Ultrafast mode](https://developers.openai.com/api/docs/guides/ultrafast-mode)
- [Flex processing](https://developers.openai.com/api/docs/guides/flex-processing)
- [Background mode](https://developers.openai.com/api/docs/guides/background)
- [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
- [Batch API](https://developers.openai.com/api/docs/guides/batch)
- [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Deprecations](https://developers.openai.com/api/docs/deprecations)

## See also

- [OpenAI API: Batch Processing](openai-api-batch.md) (OpenAI Batch API)
- [OpenAI API: Tracking Spend](openai-api-tracking-spend.md) (OpenAI spend tracking)
