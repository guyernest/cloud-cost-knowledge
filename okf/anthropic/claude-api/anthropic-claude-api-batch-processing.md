---
type: "ServiceGuide"
title: "Claude API: Batch Processing"
description: "Helps cut a Claude API bill by sending work that can wait through the Message Batches API."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "anthropic", "claude-api"]
sources:
  - {title: "Batch processing", resource: "https://platform.claude.com/docs/en/build-with-claude/batch-processing"}
  - {title: "Pricing", resource: "https://platform.claude.com/docs/en/about-claude/pricing"}
  - {title: "Models overview", resource: "https://platform.claude.com/docs/en/models/overview"}
  - {title: "Prompt caching", resource: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"}
  - {title: "Optimizing for cost and intelligence", resource: "https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence"}
tree_path: "claude-api/batch-processing"
aliases: ["Claude Batch API"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Claude Batch API

*Prices as of 2026-12-31; check the Anthropic pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

The Message Batches API charges all usage at 50 percent of the standard API prices. In exchange, you do not get the answer right away.

The prices are in US dollars per million tokens on the Claude API, for the four latest models.

| Model | Batch input | Batch output |
|---|---|---|
| Claude Fable 5.2 | $4 | $20 |
| Claude Opus 5.6 | $2 | $10 |
| Claude Sonnet 5.6 | $1 | $5 |
| Claude Haiku 5.5 (for prompts up to 100,000 tokens) | $0.05 | $0.25 |
| Claude Haiku 5.5 (for prompts over 100,000 tokens) | $0.25 | $1.25 |

## What to look at first

Look for requests that nobody is waiting on, such as evaluation runs, backfills and scheduled jobs.

## When the results come

- Most batches finish within 1 hour.
- You can read the results when every request is done or after 24 hours, whichever comes first.
- A batch expires if processing does not finish within 24 hours.
- You are not billed for a request that ended in an error.
- You are not billed for a request that was canceled or expired before it was sent to the model.
- A canceled batch can still hold results for requests that were processed first.
- Results can be downloaded for 29 days after the batch was created.

## Limits

- One batch holds at most 100,000 requests or 256 MB, whichever is reached first.
- Each request needs `max_tokens` of at least 1.
- High demand can slow processing, and then more requests can expire.
- A batch can go slightly over the spend limit of its workspace.
- The order of results is not guaranteed, so give each request a `custom_id`.

## What combines with caching

- The price reductions of prompt caching and batches stack.
- Cache hits in a batch are best effort, because requests run at the same time and in any order.
- Anthropic reports typical hit rates from 30 percent to 98 percent, depending on traffic.
- For a large shared prefix, first send a batch with a single request that carries it and a 1-hour cache block. When it is done, send the rest.

## What a batch leaves out

- Streaming, fast mode, server-side fallback and `max_tokens: 0`
- Async tools, message threads, Resumable Messages and the `server_timeout_minutes` setting
- Claude Managed Agents sessions, which have no batch mode
- Zero data retention, for which batch processing is not eligible

## A calculated example

The example assumes:

- Claude Sonnet 5.6 and no caching
- 10,000 documents
- 3,000 input tokens and 200 output tokens for each document

At standard prices, Claude Sonnet 5.6 costs $2 per million input tokens and $10 per million output tokens.

| Way | Input | Output | Total |
|---|---|---|---|
| Standard | $60 | $20 | $80 |
| Batch | $30 | $10 | $40 |

## When not to batch

- A person or another system is waiting for the answer.
- The result is worth nothing if it comes a day late, or not at all.
- Each step needs a result from your own tool first, so each step would be a new batch.

## Sources

- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Models overview](https://platform.claude.com/docs/en/models/overview)
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)

## See also

- [Claude API: Prompt Caching](anthropic-claude-api-prompt-caching.md) (Claude prompt caching)
