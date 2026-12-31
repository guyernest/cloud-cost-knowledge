---
type: "ServiceGuide"
title: "OpenAI API: Tracking Spend"
description: "Shows where to see, export and limit OpenAI API spend, and what a budget does and does not stop."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["prices-as-of-2026-12-31", "openai", "openai-api"]
sources:
  - {title: "Reviewing API usage and costs", resource: "https://help.openai.com/en/articles/10478918-reviewing-api-usage-and-costs"}
  - {title: "Managing projects in the API platform", resource: "https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform"}
  - {title: "Spend limits", resource: "https://developers.openai.com/api/docs/guides/spend-limits"}
tree_path: "api/tracking-spend"
aliases: ["OpenAI spend tracking"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** OpenAI spend tracking

*Prices as of 2026-12-31; check the OpenAI pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What decides the cost

You can only change what you can see. OpenAI's dashboard breaks spend down by line item, API key, user, project and model.

## Where to find your figures

- In the API Platform, open Analytics and select Spend for costs, or Usage for token counts.
- For the whole organization, select Organization analytics first.
- You must be an organization owner or have the Usage Dashboard permission to use the Usage Dashboard.
- Being a project owner does not by itself give that access.
- Dashboard data is shown in UTC, and recent usage may take time to appear.
- An unavailable value does not mean zero usage.
- Each organization is reported on its own, and the dashboard does not combine them.

## Export

- The Export CSV icon in the Analytics toolbar downloads activity data.
- Activity and cost data are available from 00:00 UTC 1 calendar year ago through today.
- For billed amounts, use cost data: a negative activity row alone does not mean your invoice was credited.
- For your own programs, the Usage API reports tokens and requests, and the Costs API reports spend.
- These APIs need an organization Admin API key with read access to the Usage API.

## Projects

Use a project for each application or environment, to separate access, limits, usage and spend. Creating a project needs the organization owner role. Projects cannot be deleted, and archiving one is permanent.

## What a budget stops and what it does not

Monthly limits and alerts exist for the organization and for each project, and where your project offers it, a hard limit can also be set on one API key.

| Control | What happens at the amount |
|---|---|
| Spend alert | A notification is sent and API requests continue |
| Hard spend limit | Affected API requests fail with error 429 |

- An organization or project limit stops requests only when you turn on Enforce a hard limit.
- Enforcement is not instantaneous, so spend can slightly exceed the amount.
- A project limit applies only to traffic billed to that project, and a key limit only to requests made with that key.
- A reached limit lasts until you raise or remove it, or until the next monthly cycle.
- Hard limits can interrupt production traffic.
- Scale Tier subscription costs belong to the organization, not to a single project.
- OpenAI also sets an approved monthly usage limit for your organization, apart from your own limits.

## A calculated example

The example assumes:

- a monthly project budget of $500
- a spend of $40 on each day of a 30-day month

| Setup | What happens |
|---|---|
| Alert only | Requests continue and the month costs $1,200 |
| Hard limit | The limit is reached on day 13, and requests of the project then fail |

## What to change

1. Give each application or environment its own project.
2. Set an alert below your limit, so that you hear of it in time.
3. Turn on a hard limit where stopping requests is acceptable.
4. Where each application has its own API key, break spend down by key to find the one that spends.

## When a limit is the wrong tool

A limit stops requests and makes none of them cheaper. Do not use it as your only control on a service that must stay up.

## Cost Coach

Cost Coach can't read OpenAI spend. You can still ask Cost Coach about these OpenAI pages.

## Sources

- [Reviewing API usage and costs](https://help.openai.com/en/articles/10478918-reviewing-api-usage-and-costs)
- [Managing projects in the API platform](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)
- [Spend limits](https://developers.openai.com/api/docs/guides/spend-limits)

## See also

- [OpenAI API: Choose a Model for the Price of the Work](openai-api-model-choice.md) (OpenAI model choice)
