---
name: seo
description: "How Doku works for organic search: tracked keywords and their ranks, paid keyword and competitor research, Search Console's synced data, indexing and sitemaps, backlinks, and the site audit. Use when a person asks where they rank, what keywords to target, why search traffic moved, whether Google indexed a page, to track keywords, submit a sitemap or audit the site. Not for AI assistants' answers (aeo), ads (ppc), or building the pages themselves (site)."
---

# Organic search with Doku

Every SEO object in Doku is either watched on a schedule or looked up once, and the two are paid and read
differently:

- **Watched, stored, free to read.** Tracked keywords (one text in one market, checked weekly or daily in Google's
  top 100, on the plan's keyword slots); Search Console's search data, synced nightly once the person connected it;
  each page's index status, checked daily by Doku; the backlinks of the project and the competitors chosen for
  Backlinks, read weekly; the hosted audit's weekly crawl of Production. All of it is data, the same in every
  environment, and Analytics and the stored tools read it at no cost.
- **Looked up once, paid or rationed.** Keyword research, the results ranking for a keyword, a domain's ranked
  keywords and a domain's backlink summary spend the workspace's credits per call. A live Search Console query or a
  page inspection spends Google's quota for the property, which Doku's own daily checks share.
- **Code.** The audit's rules (Doku's and the project's own, with their severities), the insights that look for
  search opportunities, and the topics and clusters every search report groups by live in the site's code: changed in
  a sandbox and promoted like any page, as the `site` skill says.
- **Data the person keeps.** Tracked keywords and competitors. Competitors are one list, each used in the areas chosen
  for it: Search brings rank comparisons, the keywords they rank for and their site speed; Backlinks their weekly links.

## How the work goes

**A question about search** ("where do we rank", "what dropped", "which searches show us but don't get clicks"):
`insights_list` first, since the project's search insights have already run; then `analytics_query` over the stored
search and rank metrics (`search_*` from Search Console, `rank_*` from tracked keywords, split by query, page,
keyword or site); `ranks_list` for each tracked keyword's place and history, with `competitors: true` beside the
project's. Only then the live `search_console.query`, for what the sync doesn't hold: today, the last days before
`through`, a filter the stored table can't express. An empty live answer says nothing about the stored copy.

**Finding keywords and choosing what a page should target:** look at what was researched and picked before you buy
more: it's kept, and free to read. Then `keywords_search` from a few words, a page or a site, for demand and
difficulty, and `serps_get` on the few keywords that matter, to see what kind of page wins. Pick the few worth using
with `keywords_track`, each with why it fits this business: a short list a person can act on, not everything found. `ranked_keywords_list` shows what a competitor ranks for. The
project's own rankings come from Search Console and tracked keywords, free and Google's own, never from paid
research on its own domain.

**Tracking:** `keywords_track` adds, changes and removes tracked keywords and says the slots left; new ones are
checked at once, then on their schedule. Tracking a competitor's place needs no slot of its own: choose it for Search.

**Indexing and sitemaps:** Doku submits each placement's sitemap to Search Console itself once the placement is
live, and `stack_get` says how Google read each. `search_console.submit_sitemap` is for a sitemap of the site's own,
at the address the person names or their robots.txt lists. For many pages, the daily index checks already answer
through `analytics_sql_run`; `search_console.inspect_url` is for one page now, such as one just published.

**The audit:** `audit_findings_list` reads the latest weekly crawl, grouped by rule or page. The audit's `run`
operation checks one page now or starts a crawl, within the plan's weekly pages. On the Free plan the hosted audit is
off; the answer names the free local tool that runs the same rules.

## Who decides

- **Credits are the workspace's money.** Each paid tool says its price. Buy what the decision needs (most checks
  need the first 10 results or the first 100 rows), and say what a round of research cost when you report it.
- **Tracking is the person's list.** Add, change or remove tracked keywords when they asked for that, or after they
  agree to what you propose. An immediate re-check costs money: ask first.
- **Which competitors are read is the person's choice.** In Search and Backlinks nothing is read of a competitor until
  it's chosen there, and each project has limited places. When the work needs one and nobody is chosen, propose who and
  why, and choose them once the person agrees.
- **Connecting Search Console is the person's.** Without it, Search Console's data and the indexing checks wait;
  `stack_check` gives the step to send them.
- **Code changes go through the sandbox.** A title, a redirect, an audit rule's severity: the `site` skill's
  workflow, published when the person agrees.

## What things mean

- **A handle is not an answer.** Research that takes a while answers with a handle, which `result_get` reads free;
  calling the research again buys it again.
- **Two positions.** Search Console's position is Google's average over every impression of a query; a tracked
  rank is Doku's check of one keyword, on one device, in one market, on its day. They differ, and neither is wrong:
  name which one you quote.
- **Research numbers aren't Google's.** Search volume, ranked keywords and backlinks come from a research service's
  own data: compare domains and keywords with each other, never with Search Console's clicks and impressions.
- **The audit and the site check are the same rules.** A finding on a Doku page is fixed in its code and shows clean
  in the sandbox's check before it goes live; a finding on the customer's own pages is a change in their code.

## Rules

- Read what Doku already stored before anything live or paid: insights, then Analytics, then the stored tools.
- Track or change tracking only on the person's word.
- Spend credits only on research the task needs, and read a handle with `result_get`, never by calling again,
  which pays again.
- Every refusal has a `fix`: do what it says.
