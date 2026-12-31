---
type: "ServiceGuide"
title: "OpenAI API: Batch Processing"
description: "Helps cut an OpenAI API bill by sending work that can wait through the Batch API."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "openai", "openai-api"]
sources:
  - {title: "Batch API", resource: "https://developers.openai.com/api/docs/guides/batch"}
  - {title: "Batch API FAQ", resource: "https://help.openai.com/en/articles/9197833-batch-api-faq"}
  - {title: "Pricing", resource: "https://developers.openai.com/api/docs/pricing"}
  - {title: "Prompt caching", resource: "https://developers.openai.com/api/docs/guides/prompt-caching"}
tree_path: "api/batch"
aliases: ["OpenAI Batch API"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** OpenAI Batch API

*Prices as of 2026-12-31; check the OpenAI pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

The Batch API takes a file of requests and runs them asynchronously, at a 50% discount compared with the synchronous APIs. The completion window is 24 hours, and you cannot set another one.

The prices are in dollars per million tokens, for requests with up to 272,000 input tokens.

| Model | Standard input | Batch input | Standard output | Batch output |
|---|---|---|---|---|
| gpt-6.3-astra | $8 | $4 | $40 | $20 |
| gpt-6.2-sol | $2 | $1 | $10 | $5 |
| gpt-6.1-terra | $1 | $0.50 | $5 | $2.50 |
| gpt-6-luna | $0.10 | $0.05 | $0.50 | $0.25 |

The Batch price table also lists cached-input and cache-write prices for these four models. For `gpt-4.1` and `gpt-4o`, it lists no cached-input price.

## What fits a batch

- Evaluations, classification of large datasets and embedding of content collections.
- Other work whose result can come up to a day later.

## What a batch does not do

- Streaming is not supported.
- Only some endpoints can be used, among them Responses, Chat Completions and embeddings.
- Most models support it, not all, so check the model page.
- One input file holds requests for a single model.
- Zero data retention does not apply to the Batch API, also when your organization has it.

## Limits

- A batch can hold up to 50,000 requests in an input file of up to 200 MB, and an embeddings batch at most 50,000 embedding inputs.
- You can create up to 2,000 batches per hour.
- The input tokens that wait in your queue are limited for each model, and background requests with a `2h` or `8h` window share that limit.
- Splitting work into more batches does not get around the queue limit.
- Batch jobs do not count toward the standard rate limits of a model.

## When a batch does not finish

- A batch that does not finish in time expires, and its unfinished requests are cancelled.
- Results of completed requests stay available in the output file, and you are charged for the tokens of completed requests.
- A cancelled batch can take up to 10 minutes to stop, and completed work is still billed.
- Results can come back in another order, so match them by `custom_id`.
- By default, output and error files expire 30 days after they are created.

## What to change

1. Find the work that nobody is waiting for.
2. Give each request its own `custom_id`, and put one model in each file.
3. Download the results before the files expire.
4. After a cancelled or expired batch, send again only the requests that did not succeed.

## A calculated example

The example assumes:

- `gpt-6.2-sol`
- 200,000 requests in a month
- 800 input tokens and 300 output tokens for each request, reasoning tokens included
- each file stays under the size limit

A prompt of 800 tokens is below the 1,024-token caching minimum, so nothing is cached.

| Processing | Input for the month | Output for the month | Total for the month |
|---|---|---|---|
| Standard | $320 | $600 | $920 |
| Batch | $160 | $300 | $460 |

The requests need at least 4 batches, because one batch holds up to 50,000.

## When not to use a batch

- Someone is waiting for the answer.
- Each step needs the result of the step before, as in many agent loops.
- Your data rules require zero data retention.

The page on OpenAI processing tiers describes other ways to pay less for work that can wait.

## Where to see your figures

Cost Coach can't read OpenAI spend. The page on tracking OpenAI spend tells where to find your figures.

## Sources

- [Batch API](https://developers.openai.com/api/docs/guides/batch)
- [Batch API FAQ](https://help.openai.com/en/articles/9197833-batch-api-faq)
- [Pricing](https://developers.openai.com/api/docs/pricing)
- [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
