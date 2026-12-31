---
type: "ServiceGuide"
title: "Claude API: Tracking Spend"
description: "Shows where to see and limit Claude API spend, and what Cost Coach reads from your organization."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "anthropic", "claude-api"]
sources:
  - {title: "Usage and Cost Analytics API", resource: "https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api"}
  - {title: "Usage and Cost API (legacy)", resource: "https://platform.claude.com/docs/en/manage-claude/usage-cost-api"}
  - {title: "Workspaces", resource: "https://platform.claude.com/docs/en/manage-claude/workspaces"}
  - {title: "Rate limits", resource: "https://platform.claude.com/docs/en/api/rate-limits"}
  - {title: "Batch processing", resource: "https://platform.claude.com/docs/en/build-with-claude/batch-processing"}
  - {title: "Admin API keys and tokens", resource: "https://platform.claude.com/docs/en/manage-claude/admin-api-keys"}
  - {title: "Workload Identity Federation reference", resource: "https://platform.claude.com/docs/en/manage-claude/wif-reference"}
tree_path: "claude-api/tracking-spend"
aliases: ["Claude spend tracking"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Claude spend tracking

*Prices as of 2026-12-31; check the Anthropic pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

Anthropic's reports break token usage and cost down by model and workspace, among others. You can only change what you can see, so look at those two first.

## Where to look

- The Usage page and the Cost page of the Claude Console show your past usage and cost.
- The Usage and Cost Analytics API, in beta, reports the same kind of data to your own programs. The older Usage and Cost API is now called legacy.
- These APIs need an admin credential. An individual Console account cannot create an Admin API key, and the claude.ai Team plan has no Admin API.
- The analytics cost report gives amounts after discounts and before credits, as decimal strings in cents.

## How late the figures are

- The analytics data typically refreshes within 4 hours and can take up to 24 hours.
- Values can change later, and there is no fixed date after which a month is final.

## Workspaces and spend limits

Use a workspace for each project, environment or team. The Start, Build and Scale usage tiers each carry a monthly spend cap, and the Custom tier has none. You can set a lower limit yourself.

| Usage tier | Monthly spend cap |
|---|---|
| Start | $500 |
| Build | $1,000 |
| Scale | $200,000 |

- At the cap of your tier, API usage pauses until 00:00 UTC on the first day of the next month, unless you get a higher limit sooner.
- At a limit you set yourself, requests return an error that says when access resumes. Raising or removing the limit restores it sooner.
- A workspace limit can lie below the limit of the organization, and cannot raise it.
- Batches might go slightly over the spend limit of a workspace.
- A limit on the default workspace might not count or stop some usage there, such as playground, Managed Agents sessions and Claude Code signed in with a Console account. The limit of the organization still applies.
- If Anthropic bills you directly, you can set email alerts for when a workspace spends an amount you choose.

## A calculated example

The example assumes a monthly limit of $400 that you set for one workspace, and a spend of $30 on each day.

The workspace reaches the limit on day 14 of the month. From then on its requests fail until access resumes, unless you raise the limit.

## What Cost Coach shows

- `get_anthropic_spend` shows your Claude API spend by model, workspace or API key, for a month or a date range, and how fresh the data is.
- `get_total_spend` adds the other connected providers, with one total for each currency.
- The `get_anthropic_spend` answer says when Anthropic's data was last refreshed, and that figures can still change, also for past months.
- When a month of the period has no data yet, it shows no amount for the period.
- Cost Coach reads the analytics reports, so their delay applies to its answers.
- The Claude tool does not cover Claude plans on claude.ai, or Claude on Amazon Bedrock, which shows in your AWS spend.

## What you grant Cost Coach

- For a Claude Console organization, Anthropic has no permission for cost data that only reads, so the connection has the organization admin scope (`org:admin`).
- That scope could manage members, workspaces, API keys, service accounts and federation rules.
- It cannot call Claude by itself, but it could be used to create access that can.
- Cost Coach reads only four addresses, and changes nothing: cost, usage, workspace names and API key names.
- The access covers the whole organization, also when the rule names a single workspace.
- Cost Coach reads when you connect, when you ask a question and for your weekly email.
- Each question and each weekly email uses a new token that expires in five minutes and is not stored.
- Your weekly email contains spend totals and the names of your largest services or models.
- To end the access, archive the federation rule in the Claude Console.

## When a limit is the wrong tool

- A limit stops requests and makes none of them cheaper. Do not use it as your only control on a service that must stay up.

## Sources

- [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api)
- [Usage and Cost API (legacy)](https://platform.claude.com/docs/en/manage-claude/usage-cost-api)
- [Workspaces](https://platform.claude.com/docs/en/manage-claude/workspaces)
- [Rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Admin API keys and tokens](https://platform.claude.com/docs/en/manage-claude/admin-api-keys)
- [Workload Identity Federation reference](https://platform.claude.com/docs/en/manage-claude/wif-reference)

## See also

- [Claude API: Choose a Model for the Price of the Work](anthropic-claude-api-model-choice.md) (Claude model choice)
