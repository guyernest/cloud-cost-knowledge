---
type: "ServiceGuide"
title: "Claude API: Tokens and Context"
description: "Helps cut a Claude API bill by controlling output, thinking, long prompts, images and documents."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "anthropic", "claude-api"]
sources:
  - {title: "Pricing", resource: "https://platform.claude.com/docs/en/about-claude/pricing"}
  - {title: "Thinking pricing", resource: "https://platform.claude.com/docs/en/build-with-claude/thinking/pricing"}
  - {title: "Effort", resource: "https://platform.claude.com/docs/en/build-with-claude/effort"}
  - {title: "Token counting", resource: "https://platform.claude.com/docs/en/build-with-claude/token-counting"}
  - {title: "Vision", resource: "https://platform.claude.com/docs/en/build-with-claude/vision"}
  - {title: "PDF support", resource: "https://platform.claude.com/docs/en/build-with-claude/pdf-support"}
  - {title: "Optimizing for cost and intelligence", resource: "https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence"}
tree_path: "claude-api/tokens-and-context"
aliases: ["Claude tokens and context"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Claude tokens and context

*Prices as of 2026-12-31; check the Anthropic pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

You pay for the tokens you send and the tokens the model writes. An output token costs more than an input token: on Claude Sonnet 5.6, $10 against $2 per million tokens.

## What is billed as output

- The answer text, tool calls and thinking all count as output.
- Thinking has no separate price: its tokens are billed as output tokens, whether or not the response shows them.
- Hiding the thinking text does not lower the bill.
- Thinking from earlier turns that stays in the context is billed as input.
- `usage.output_tokens` is the number that is billed for a response.

## Effort and thinking

- The effort setting steers how many tokens Claude spends. A lower level is cheaper and faster, and gives up some capability.
- On the Messages API, Claude Opus 5.6, Claude Sonnet 5.6 and Claude Haiku 5.5 use `medium` when you set nothing, and Claude Fable 5.2 uses `high`.
- Set the level yourself and test it on your own tasks.
- `max_tokens` is a hard limit on thinking and text together, and a limit that is too low cuts off the answer.
- Changing effort at the top level during a cached conversation can end part or all of the cache.

## A calculated example

The example assumes one request to Claude Sonnet 5.6 with a 2,000-token prompt, 3,000 tokens of thinking and a 500-token answer, without caching.

| Part | Billed as | Cost |
|---|---|---|
| Prompt | input | $0.004 |
| Thinking | output | $0.030 |
| Answer | output | $0.005 |

Thinking is the largest part. At 10,000 such requests a month, the total is $390, of which $300 is thinking.

## Long prompts

- Claude Fable 5.2, Claude Opus 5.6 and Claude Sonnet 5.6 keep standard prices across the full 1M token context window.
- On Claude Haiku 5.5, a prompt over 100,000 tokens makes every token of the request cost 5 times as much.
- Before you add context editing, measure it: in Anthropic's test it cost more than it saved on a short run and changed nothing on a long one.

## Count before you send

- The token counting endpoint estimates the input tokens of a request before you send it. It is free to use and has its own rate limits.
- It refuses requests with the MCP connector or with server tools other than the advisor tool, and images or documents given by `url` or `file`.
- Claude 4.7 and later models make about 30% more tokens from the same text than earlier ones, so count again on the model you plan to use.

## Images and documents

- An image costs one visual token for each block of 28×28 pixels, counted after it is scaled down to the model's limit.
- Claude 4.7 and later models take up to 4,784 visual tokens for one image, and other models up to 1,568.
- An image of 1920x1080 pixels costs 2,691 tokens on a Claude 4.7 or later model and 1,560 on the other models.
- A PDF page typically uses 1,500 to 3,000 text tokens, and its page image at most 1,568 visual tokens on every model.
- When you do not need the detail, scale images down before you send them.

## When not to cut

- Do not lower effort without checking the results: a task that fails is billed, and so is the retry.
- Do not set `max_tokens` so low that you have to ask the same thing twice.

## Sources

- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Thinking pricing](https://platform.claude.com/docs/en/build-with-claude/thinking/pricing)
- [Effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting)
- [Vision](https://platform.claude.com/docs/en/build-with-claude/vision)
- [PDF support](https://platform.claude.com/docs/en/build-with-claude/pdf-support)
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)

## See also

- [Claude API: Choose a Model for the Price of the Work](anthropic-claude-api-model-choice.md) (Claude model choice)
