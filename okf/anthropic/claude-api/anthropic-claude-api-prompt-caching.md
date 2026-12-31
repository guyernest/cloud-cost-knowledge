---
type: "ServiceGuide"
title: "Claude API: Prompt Caching"
description: "Helps cut the input cost of repeated context in the Claude API, and shows when a cache write pays."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "anthropic", "claude-api"]
sources:
  - {title: "Prompt caching", resource: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"}
  - {title: "Pricing", resource: "https://platform.claude.com/docs/en/about-claude/pricing"}
  - {title: "Optimizing for cost and intelligence", resource: "https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence"}
tree_path: "claude-api/prompt-caching"
aliases: ["Claude prompt caching"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Claude prompt caching

*Prices as of 2026-12-31; check the Anthropic pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

By default, each turn of an agent task sends the whole conversation again, with the system prompt and the tool definitions. With caching, you pay a write price when a prefix is stored and a lower price when a later request reads it.

## What is cached, and in which order

- The cache holds the start of the request: `tools`, then `system`, then `messages`, up to and including the marked block.
- A hit needs 100 percent identical text and images up to that block.
- One `cache_control` field on the request turns on automatic caching. You can also mark blocks yourself, with up to 4 breakpoints.
- A prompt below the model's minimum is not cached, and no error is returned.
- The minimum is 512 tokens on Claude Fable 5.2, Claude Opus 5.6, Claude Sonnet 5.6 and Claude Haiku 5.5, and more on some older models.

## Lifetimes and prices

- An entry lasts 5 minutes by default, or 1 hour if you ask for it.
- The lifetime starts with the request that writes or reads the entry, not when its response ends.
- Each use of the cached content renews the lifetime at no extra cost.
- A write costs 1.25 times the input price for 5 minutes, and 2 times the input price for 1 hour.

| Model | Cache hit multiplier | Cache hit price per million tokens |
|---|---|---|
| Claude Fable 5.2 and Claude Mythos 5.2 | 0.025x | $0.20 |
| Claude Fable 5.1 and Claude Mythos 5.1 | 0.025x | $0.25 |
| Claude Opus 5.6 and Claude Opus 5.5 | 0.05x | $0.20 |
| Claude Sonnet 5.6 and Claude Sonnet 5.5 | 0.05x | $0.10 |
| All other models | 0.1x | see the price list |

## When a write pays

A reuse is a later request that reads the prefix while the entry lives. Here a write pays when caching costs less than no caching. Costs are in multiples of the prefix's normal input price.

| Lifetime | Hit price | Pays from | Cost there, with and without caching | Cost at one reuse less |
|---|---|---|---|---|
| 5 minutes | 0.1x | 1 reuse | 1.35 and 2 | 1.25 and 1 |
| 5 minutes | 0.05x | 1 reuse | 1.30 and 2 | 1.25 and 1 |
| 5 minutes | 0.025x | 1 reuse | 1.275 and 2 | 1.25 and 1 |
| 1 hour | 0.1x | 2 reuses | 2.20 and 3 | 2.10 and 2 |
| 1 hour | 0.05x | 2 reuses | 2.10 and 3 | 2.05 and 2 |
| 1 hour | 0.025x | 2 reuses | 2.05 and 3 | 2.025 and 2 |

The two costs are never exactly equal at a whole number of reuses.

## A calculated example

The example assumes:

- Claude Sonnet 5.6 and a fixed prefix of 50,000 tokens
- 100 requests, each starting within 5 minutes of the one before
- the first response has started before the second request is sent

Claude Sonnet 5.6 costs $2 per million input tokens, $2.50 for a 5-minute write and $0.10 for a hit.

| Case | What is billed for the prefix | Cost |
|---|---|---|
| No caching | 100 requests at the input price | $10.00 |
| With caching | 1 write and 99 hits | $0.62 |

## What ends a hit

A change at one level of the order ends that level and all later ones.

| What changes | What is lost |
|---|---|
| Tool definitions | the whole cache |
| Web search or citations switched on or off | system and messages |
| Switching between fast and standard speed | system and messages |
| `tool_choice`, or adding or removing images | messages |
| Thinking settings | messages, and on some models tools and system too |
| Effort setting | can end messages, and on some models tools and system too |
| Output format | the cache of that conversation |

- A timestamp or other per-request text ahead of the stable part turns every request into a full cache write.
- On models with per-message effort, an effort change sent that way keeps the cache.
- On Claude Haiku 4.5 and other older models, a user message that is not a tool result drops earlier thinking, and the messages after it, from the cache.
- Parallel requests can hit an entry only after the first response has started.
- On the Claude API, each workspace has its own cache.

## Check that it works

- Read `cache_creation_input_tokens` and `cache_read_input_tokens` in the response.
- `input_tokens` counts only the tokens after the last breakpoint.
- On Claude Haiku 5.5, cache reads and writes count toward the prompt length that decides the higher price.

## When not to cache

- The start of your prompt differs from one request to the next.
- Nothing reads the entry before it ends: a write alone costs more than no caching.

## Sources

- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)

## See also

- [Claude API: Choose a Model for the Price of the Work](anthropic-claude-api-model-choice.md) (Claude model choice)
