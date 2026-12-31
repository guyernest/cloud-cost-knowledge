# Cloud Cost Knowledge

Short pages on reducing cloud spend: what drives a service's cost, quick wins,
larger changes, what to watch, and how to tag its resources. They are written in
Open Knowledge Format (OKF), as plain Markdown, and are the cost knowledge that
the Cost Coach assistant reads. The first collection covers AWS. Other providers
can be added beside it.

## Before you rely on a page

- **Most pages are unverified.** Their status says `unverified`: nobody has
  checked them. Treat such a page as a draft and check what it says before you
  act. A page whose status says `verified` shows the line "Verified on" a date
  "against the sources listed below". On that date a named person, or, where the
  line says "by an AI agent (Claude)", that AI agent, checked every price and
  rule on the page against the provider's official pages under its "Sources". It
  says nothing about changes after that date.
- **Prices are dated, not current.** A page that states a price says
  "Prices as of" a date. Prices change, and they differ between regions. The
  [AWS pricing pages](https://aws.amazon.com/pricing/) are the authority.
- **Not affiliated with AWS.** This project is not affiliated with, sponsored by
  or reviewed by Amazon Web Services. AWS service names are trademarks of their
  owner and are used only to say what a page is about.

## Browse

Start at the [collection index](okf/index.md). Pages are under
`okf/<provider>/<section>/`, and every folder has an `index.md` that lists its
pages.

## How a page is laid out

**File name.** The provider, then the page's place in the tree (`tree_path`),
with every `/` and `_` written as `-`. The page at `networking/nat-gateway` of
AWS is `okf/aws/networking/aws-networking-nat-gateway.md`. A search service uses
the file name as the page's id, so it never changes.

**Frontmatter.** `type`, `title`, `description`, `status`, `tags`, `sources`,
`tree_path`, `aliases`, `usage_types`, `related_patterns` and, on a page with
prices, `prices_as_of`.

**Body, in this order.**

1. `**Also known as:**` with every alias, as visible text.
2. On an AWS page, `**Cost Explorer usage types:**` with the page's usage
   types. Every AWS page has this line; one without usage types says `none
   specific to this topic`. Pages of other providers have no such line and an
   empty `usage_types`.
3. On some pages, `**Shared with other services:**` with usage types that more
   than one service bills under.
4. On a page with prices, `*Prices as of YYYY-MM-DD; check the AWS pricing
   page.*` with the date of `prices_as_of`.
5. The text.
6. `## See also`, when the page links to others. Each line is a link followed by
   the target page's topic key in parentheses, for example `(Savings Plans)`.
   The topic key is the target's first alias: it names the page to a reader who
   has the text but cannot open the link.

## Use it

The bundle is the `okf/` directory. A consumer should build from an explicitly
chosen commit, record that commit, and adopt a newer one on purpose. A change
here does not reach a consumer by itself.

## Contribute

Corrections and new pages are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for
the rules, the checks and who reviews.

## License and attribution

The pages and documentation are licensed under **CC BY 4.0**; scripts and
workflow configuration use **MIT**. See [LICENSE](LICENSE) and
[LICENSE-CODE](LICENSE-CODE). Credit the Cloud Cost Knowledge contributors and
link to the source revision.
