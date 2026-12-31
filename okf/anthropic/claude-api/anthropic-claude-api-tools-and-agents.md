---
type: "ServiceGuide"
title: "Claude API: Tools and Agents"
description: "Helps cut the cost of tools and agent loops on the Claude API: tool fees, tool definitions and repeated history."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "anthropic", "claude-api"]
sources:
  - {title: "Pricing", resource: "https://platform.claude.com/docs/en/about-claude/pricing"}
  - {title: "Optimizing for cost and intelligence", resource: "https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence"}
  - {title: "Prompt caching", resource: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"}
  - {title: "Effort", resource: "https://platform.claude.com/docs/en/build-with-claude/effort"}
tree_path: "claude-api/tools-and-agents"
aliases: ["Claude tools and agents"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Claude tools and agents

*Prices as of 2026-12-31; check the Anthropic pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

A tool that runs on your side is priced like any other request: you pay for input and output tokens. Tools that run on Anthropic's side can add charges of their own.

## Fees of server tools

| Tool | Charge on top of tokens |
|---|---|
| Web search | $10 for 1,000 searches |
| Web fetch | none |
| Code execution with web search or web fetch | none |
| Code execution without them | $0.05 for each hour and container, after 1,550 free hours in a month |

- The free code execution needs `web_search_20260209`, `web_fetch_20260209` or a later version of these tools.
- Code execution time has a minimum of 5 minutes.
- Without those web tools, a request that includes files is billed execution time even if the tool is not called.
- A web search that fails with an error is not billed.
- Search results count as input tokens, in the same turn and in later turns.
- A Claude Managed Agents session also costs $0.08 for each hour it is in `running` status.

## What a tool definition adds

- Tool names, descriptions and schemas are input tokens of each request that sends them, unless you defer their loading.
- When a request has tools and `tool_choice` is `auto` or `none`, Claude Opus 5.6 and Claude Sonnet 5.6 add 285 tokens of tool instructions, and Claude Haiku 5.5 adds 286.
- On Claude 4.7 and later models, the bash tool adds 325 tokens and the text editor tool 974.
- Tool search with deferred loading loads a definition only when it is needed.

## Why an agent pays for its history again

- By default, each turn sends the system prompt, the tool definitions and all earlier turns again.
- A task of 40 turns sends its first turn 40 times, so the cost grows with about the square of the number of turns.
- Caching does not stop the resending, but each resend costs a tenth as much or less.
- A change to a tool definition ends the whole cache.

## What to look at first

1. Count the turns and the input tokens of your costliest tasks.
2. Look for tool definitions that are sent and never used.
3. Turn on caching before you change anything else in an agent loop.
4. Try lower effort: it also means fewer and shorter tool calls.

## A calculated example

The example assumes:

- an agent task of 10 turns on Claude Sonnet 5.6
- a first turn of 10,000 input tokens, and 2,000 more on each later turn
- a 5-minute cache that each turn extends with what is new, with every turn inside its lifetime
- output tokens left out, because they cost the same both ways

Claude Sonnet 5.6 costs $2 per million input tokens, $2.50 for a 5-minute cache write and $0.10 for a cache hit.

| Way | Full-price input | Cache writes | Cache reads | Input cost |
|---|---|---|---|---|
| No caching | 190,000 | 0 | 0 | $0.38 |
| Caching | 0 | 28,000 | 162,000 | $0.0862 |

## When not to cut

- Keep a tool that the task needs: a failed task is billed, and so is the retry.
- Do not edit tool definitions in the middle of a cached task to save a few tokens.

## Sources

- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Effort](https://platform.claude.com/docs/en/build-with-claude/effort)

## See also

- [Claude API: Prompt Caching](anthropic-claude-api-prompt-caching.md) (Claude prompt caching)
