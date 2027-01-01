# Changelog

Every version of the Doku plugin, newest first. Claude Code offers an update when the version changes.

## 3.5.0

- The `ppc` skill sorts the searches your Google ads showed for: it proposes which to block, by bucket, says which past
  searches a block would have stopped, and leaves alone the ones you keep.
- The `ppc` skill finds keywords for your ads with Google's own Keyword Planner, free, and says why, where each would go
  and at what bid before it adds any.
- The `seo` skill looks at what was researched and picked before it buys more, and picks a short list of keywords, each
  with why it fits your business.

## 3.4.0

- The `site` skill sets your site's colours, fonts and corners from your own site before the first page, and shows you.
- The `page-sets` skill says when a page's text is better with a table, a diagram, a chart or an image, and that a page
  that needs none has none.

## 3.3.0

- The `onboarding` skill saves what setup waits for first, then fills the rest of the guides and suggests the first facts
  about your business. What only you know comes last, asked together: your strategy, which facts are right, and what you
  tried before.

## 3.2.1

- The `forms` skill knows that a Google Sheets account opens only the sheets you choose for the project, and asks you to
  add one before the code names it.

## 3.2.0

- The marketing document is now five short guides: what you sell, who buys, your strategy, how you sound and how your
  images look. Your agent reads the ones for the work before it starts, and you can add your own for one collection or
  campaign.
- What tests and campaigns showed, and what you decided, are saved as learnings your agent searches before it chooses.
- The `onboarding` skill fills in the product and customers guides, and the `site` and `page-sets` skills read the
  guides for the page or collection they work on.

## 3.1.5

- The `analytics` skill reads insights as findings: problems and opportunities, each with when it first appeared.
  Guards are gone; a rule on ad spend is a live insight, and Doku no longer pauses ads by itself.

## 3.1.4

- The `forms` skill knows that a form can email people about each submission: only you say who gets the emails, in
  Settings › Connectors, and only Production emails them.

## 3.1.3

- The `seo`, `aeo` and `ppc` skills know that each competitor is used only in the areas chosen for it (AI answers,
  Search, Backlinks, Ads), and propose who to follow and ask you before choosing.
- The `onboarding` skill starts your competitors in AI answers alone and leaves the other areas for when you need them.

## 3.1.2

- The `ppc` skill says what decides whether an ads change asks you first: the permission an owner sets for each ad
  account on Doku's Agent permissions page, with its daily limit.

## 3.1.1

- The `site` and `page-sets` skills look for an image your project already has before asking you for one, uploading one
  or making one.
- The `site` skill never shows a generated picture as your real product, a customer or someone on your team.

## 3.1.0

- One sign-in can cover several workspaces: tick the ones your agent may work in, and sign in again to change them. The
  `onboarding` skill says how to name a project when there are several (`workspace/project`), and to keep one
  workspace's data out of another unless you ask.
- The README is plain text: the steps for adding Doku to each app are on the Your agent page in Doku, where they stay
  current.

## 3.0.8

- The `aeo` skill says Doku asks the same four questions about each brand in an answer on every project, sentiment's two
  among them, and that a project adds only its own beside them.

## 3.0.7

- The `analytics` skill says your agent makes project keys with `stack.keys_create`: a sandbox key it sees, or a
  Production key Doku places in the site's environment once the person approves, never shown.

## 3.0.6

- The `ppc` skill says qualified and closed leads go to an Import-from-clicks conversion action, which Doku now sends
  to, since Google refuses their categories on a Website action.
- The `ppc` and `stack` skills cover TikTok Ads beside Google Ads and Meta Ads: its connection, its pixel's test events
  from a sandbox, `ttclid`, and its reports through the catalogue.
- The `forms` skill says a destination names a slot of `doku.config.ts`'s `connections`, that a derived field reads
  through a slot the same way (reads only), and that Promote waits for an account to fill each slot the build uses.

## 3.0.5

- The manifest names the plugin's icon, so Anthropic's directory shows Doku's icon on the listing.

## 3.0.4

- The `ppc` skill says conversions go to a Google Ads Website conversion action, never an upload action, so your agent
  creates the kind Doku sends to.

## 3.0.3

- The `seo` skill names the audit's run operation in words, so no skill text reads as a web address.

## 3.0.2

- The plugin's server address matches Doku's connector in the Claude directory exactly.
- The README no longer describes growth playbooks and skills being read through Doku's tools.

## 3.0.1

- The `onboarding` skill no longer tells your agent to put the server's answers ahead of the skill, or to look up
  playbooks on the server. The skills are the plugin's whole instructions.

## 3.0.0

The skills were rewritten from scratch, one per area of Doku, each saying how that area works across its tools.

- Nine skills: `onboarding`, `stack`, `site`, `page-sets`, `forms`, `analytics`, `seo`, `aeo` and `ppc`.
- `site` replaces `landing-page`: every change to the site's code, from the sandbox to Production, with pages, tests,
  redirects and where pages are served. `analytics` replaces `tracking`: reading numbers, what to work on, and
  events, conversions, funnels and dashboards.
- `seo`, `aeo` and `ppc` are new: tracked keywords and research; tracked prompts and AI answers; Google Ads and Meta
  Ads changes, approvals and conversions sent to them.
- Each description says what the skill is for and what it isn't, so your agent loads the right one. Facts about one
  tool now come in that tool's answers instead.

## 2.0.1

- The skills point to Doku's tools for commands and addresses instead of spelling them out. What they teach is
  unchanged.

## 2.0.0

Doku's MCP tools were redesigned so the whole listing fits in about 195 KB instead of 535 KB. Old tool names are gone,
so update anything of yours that calls them by name.

- Tools are named `<noun>_<verb>`, such as `files_update`, `builds_publish`, `links_create`, `keywords_search` and
  `connectors_list`. Playbooks are `playbooks_search` and `playbooks_get`.
- Google Ads, Meta Ads, Search Console, GA4, Stripe and Polar operations, and Doku's rarely used ones, are now in a
  catalogue. Find them with `operations_search`, read one with `operations_get`, and call it with `operations_read`
  or `operations_run`, by an id such as `google_ads.query`.
- Everyday ad work uses the `ads_*` tools, the same on Google Ads and Meta Ads: list accounts, campaigns, ad groups,
  ads and negatives, and set status, budget, bidding and URL tags.
- Every write takes `check: true` to validate and preview without applying, and an `idempotencyKey` (a new key per
  change). It answers `done`, `waiting` (a person approves it in Doku), `refused` or `checked`.
- The six skills name the new tools and ids.

## 1.0.1

- The plugin's listing links to its documentation and to support.

## 1.0.0

- The first public version. Doku's MCP server, signed in with OAuth, and six skills:
  `onboarding`, `stack`, `landing-page`, `page-sets`, `forms` and `tracking`. Growth playbooks come through the MCP
  connection with `playbook_search` and `playbook_get`, so a new playbook reaches you without a plugin update.
