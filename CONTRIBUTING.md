# Contributing

Use a pull request to add or correct a page. Say which page or topic it is about,
what changed, your sources, and how you checked the facts. A person reviews every
change before it is merged.

## Quick start

- **Correct a page:** edit its file under `okf/`, keep its name, and describe
  your source in the pull request.
- **Change a price:** change the amount, the date (see the rules below) and name
  the source.
- **Add a page:** copy a page of the same kind, give it its own file name,
  `tree_path`, title and aliases, and add one line for it to the `index.md` of its
  folder.
- **Open the pull request:** the two checks run on it (see below).

## Author a page

A page starts like this:

```yaml
---
type: "ServiceGuide"
title: "Amazon EBS Cost Optimization Best Practices"
description: "Helps cut EBS costs from volume type mismatches and orphaned volumes."
status: "unverified"
tags: ["storage", "prices-as-of-2026-04-03"]
sources:
  - resource: "https://aws.amazon.com/ebs/pricing/"
tree_path: "storage/ebs"
aliases: ["Amazon Elastic Block Store", "Amazon EBS", "EBS"]
usage_types: ["EBS:VolumeUsage", "EBS:SnapshotUsage"]
related_patterns: []
prices_as_of: "2026-04-03"
---
**Also known as:** Amazon Elastic Block Store, Amazon EBS, EBS

**Cost Explorer usage types:** `EBS:VolumeUsage`, `EBS:SnapshotUsage`

*Prices as of 2026-04-03; check the AWS pricing page.*
```

The [README](README.md#how-a-page-is-laid-out) describes each part. Aliases and
usage types appear in the frontmatter and again as visible text. Use relative
Markdown links that stay inside `okf/`, put them under `## See also`, and end
each line with the target page's topic key in parentheses.

Keep `status: "unverified"`. A page leaves it only when a named person, or an
AI agent that is named as such, has checked every price and rule on it against
the provider's official pages. The entry in its `verified` list says which:
`by: <name of the person>` or `by: agent:claude` (the AI agent Claude), with the
day in `at`. Such a page also has:

- a visible line with that day, `*Verified on YYYY-MM-DD against the sources
  listed below.*`, or for the agent `*Verified on YYYY-MM-DD by an AI agent
  (Claude) against the sources listed below.*`, each on one line;
- a `## Sources` section with a link to every address of its `sources`;
- when it has prices, the same day in `prices_as_of`.

## Rules

- **File names never change after merge, and a merged page is not deleted.** The
  name is the page's id. The check refuses a pull request that removes one.
- **One owner per key.** A title, an alias, a usage type and a `tree_path` belong
  to exactly one page, so that a question about one of them has one answer.
- **A price change needs a new date and a source.** Update `prices_as_of`, the
  `prices-as-of-` tag and the visible "Prices as of" line together, and name the
  public page you took the price from.
- **No customer data.** No account numbers, resource ids, ARNs from a real
  account, invoices, screenshots, logs or names of people or companies. Use
  obvious placeholders in examples.
- **No text copied from AWS documentation.** Write your own explanation and link
  to the source. Do not copy anybody else's text or images without the right to
  publish them under this repository's licence.

## Add a section or a provider

Create the folder under `okf/`, give it an `index.md` with `type: "Index"`, and
link it from the index above it. A new provider gets its own folder beside
`okf/aws/`, and its file names start with its own name.

## Checks

Two checks run on every pull request and both must pass:

- `okf-check` runs the engine that the search platform uses, against the pages of
  the pull request and against the base branch.
- `okf-secret-scan` scans every commit of the pull request for secrets.

A pull request from a fork waits until a maintainer approves the run.

## Review

- **A contribution from outside needs the founder's review and approval.** The
  founder is the code owner and, for now, the only maintainer.
- **While there is one maintainer**, that maintainer may merge an own pull request
  through the administrator bypass of the branch rules, which skips the approval.
- **The automated checks can never be bypassed**, by anyone. Force pushes to the
  published branches and their deletion are refused for everyone as well.
- **This exception ends when a second maintainer joins.** From then on every pull
  request needs an approval from someone who did not write it.

## Contribution licences

By submitting a contribution, you agree to license your original content under
CC BY 4.0 and your code under MIT, as described in LICENSE and LICENSE-CODE.
Preserve existing attribution and note any changes to third-party material.
