---
type: "ServiceGuide"
title: "OpenAI API: Prompt Caching"
description: "Helps cut the input cost of repeated context in the OpenAI API, and shows when a cache write pays."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "openai", "openai-api"]
sources:
  - {title: "Prompt caching", resource: "https://developers.openai.com/api/docs/guides/prompt-caching"}
  - {title: "Pricing", resource: "https://developers.openai.com/api/docs/pricing"}
tree_path: "api/prompt-caching"
aliases: ["OpenAI prompt caching"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** OpenAI prompt caching

*Prices as of 2026-12-31; check the OpenAI pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

A prompt cache lets a later request reuse the unchanged start of a prompt, called the prefix. Prompt caching is enabled by default for supported models. Each input token is billed at one of three rates: uncached input, cached input or cache write.

On GPT-5.6 and later models:

- A cache write costs 1.25 times the uncached input price with the default 30-minute lifetime.
- In the Responses API, you can ask for a 12-hour lifetime, and the write then costs 2.5 times the input price.
- A cache read costs 0.1 times the input price on most of these models.
- On GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol and GPT-6.1 Terra, a read costs 0.05 times the input price.

Models before GPT-5.6 have no added cache-write charge.

The prices are Standard prices in dollars per million tokens, for requests with up to 272,000 input tokens.

| Model | Input | Cache write, 30 minutes | Cache write, 12 hours | Cached input |
|---|---|---|---|---|
| gpt-6.3-astra | $8 | $10 | $20 | $0.40 |
| gpt-6.2-sol | $2 | $2.50 | $5 | $0.10 |
| gpt-6.1-terra | $1 | $1.25 | $2.50 | $0.05 |
| gpt-6-luna | $0.10 | $0.125 | $0.25 | $0.01 |

## When it applies on GPT-5.6 and later

- A prefix must be at least 1,024 visible input tokens before it can be cached.
- Without any setting, OpenAI chooses where to cache: at the end of the latest eligible message, such as a user message.
- In explicit mode, you mark the breakpoints yourself. A request in that mode with no breakpoint uses no caching and writes nothing.
- The lifetime is a minimum: OpenAI may keep an entry longer.
- A read of a 30-minute entry keeps it for at least 30 minutes after that read.
- A read with the 30-minute lifetime does not restart the 12 hours of a 12-hour entry.
- A lifetime does not guarantee that every request reuses the cache.

On earlier models, caching is implicit only, the minimum length varies with the request settings, and an entry typically stays for minutes and at most 24 hours, depending on the retention setting.

## What ends a hit

- The whole prefix must match, so a change before a breakpoint ends the reuse from that change on.
- Another model, changed tool definitions or their order, another reasoning effort or verbosity setting, and compaction can all change the prefix, although supported models let you change the effort with a `configuration_update` item and keep it.
- On GPT-5.6 and later, without an explicit breakpoint there, adding text to an earlier message stops reuse of the prefix that ended with that message.
- In the Responses API, models starting with GPT-6.2 bill top-level `instructions` at the uncached input price on every request.
- Caches are not shared across organizations or across regional processing boundaries.

## What to change

1. Put stable instructions and reference material first, and changing text such as timestamps at the end.
2. Put reusable instructions in a `developer` message at the start of `input`.
3. Append new messages instead of rewriting earlier ones.
4. Keep the tool definitions unchanged, and use `allowed_tools` to limit which tools can be called.
5. On GPT-5.6 and later, when later content is unlikely to be reused, use explicit mode with a breakpoint before that content, so that you do not pay to write it.
6. Check `cached_tokens` and `cache_write_tokens` in the usage of your responses.

## When a write pays

A write pays when the cost with caching is strictly lower than without it. On GPT-5.6 and later, a prefix that is written and never read again costs more than without caching.

| Lifetime of the write | Smallest number of full reuses at which caching costs less |
|---|---|
| 30 minutes | 1 |
| 12 hours | 2 |

## A calculated example

The example assumes:

- `gpt-6.2-sol` with Standard processing
- a shared prefix of 20,000 tokens, and only that prefix is counted
- 100 requests, each within 30 minutes of the one before
- every request after the first reads the whole prefix from the cache, which OpenAI does not guarantee

| Case | Cost of the prefix for all requests |
|---|---|
| Without caching | $4 |
| One 30-minute write and 99 reads | $0.248 |

## When caching does not help

- A prompt below the minimum length is not cached.
- When the prefix changes on every request, or is not reused within its lifetime, a charged write only adds cost.

## Cost Coach

Cost Coach can't read OpenAI spend.

## Sources

- [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Pricing](https://developers.openai.com/api/docs/pricing)

## See also

- [OpenAI API: Tracking Spend](openai-api-tracking-spend.md) (OpenAI spend tracking)
