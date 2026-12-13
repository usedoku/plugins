---
name: tracking
description: "Measure campaigns, conversions and AI visibility with Doku. Declare and track events, set goals, write funnels and dashboards, and read traffic, channels, tests and revenue. Doku's Analytics also records AI answers (mentions, citations, share of voice, rank by assistant and by prompt, against competitors), ad spend by platform and campaign, and payments. Use when a person asks how a page or campaign is doing, what converts, where visitors come from, how the brand shows in ChatGPT, Perplexity or other assistants against competitors, which sites AI answers cite or are worth approaching, about ad spend or revenue, wants a dashboard or funnel, or wants conversions tracked on Doku's pages or their own site. A dashboard in Doku is always a file, doku/analytics/dashboards/<name>.ts in the project's sandbox, written with files_set: never a page, an HTML file or an artifact."
---

# Campaign tracking and conversions

Every page Doku serves measures itself with no cookies: views, clicks, form submissions, engagement and scroll
depth, by page, channel, campaign, segment and test arm. You add the conversions that matter, set them as goals,
and read the numbers with the tools. Conversions on the customer's own site or server reach Doku too.
`node_modules/@doku/site/docs/analytics.md` is the long reference: every metric, dimension, widget and the values
Doku records. Look there before telling a person Doku doesn't have something.

## Where to look: catalog, then SQL, then live

Whatever the question names, go in this order:

1. **`analytics_query`**: the catalog, the numbers a dashboard shows. Almost everything starts here.
2. **`analytics_sql_run`**: one SELECT over the same stored data, for what the catalog has no metric for. Call it with
   `schema: true` first.
3. **A live read with `operations_read`** (`ga4.query`, `search_console.query`, `google_ads.query`, `meta_ads.query`, `stripe.query`,
   `polar.query`): last, only for what stored data can't answer: today, a day past a source's `through`, or a
   dimension the sync doesn't keep.

"What should I work on" or "what's new" starts at `insights_list`: the project's recurring checks, already run.
An insight file's `display` takes the same look keys as a dashboard's, set on the file itself. Give an insight
`notify` only when its rows are problems a person should hear about in the Inbox; opportunities and reports go without.

A question that names Search Console, GA4, Google Ads, Meta Ads, Stripe or Polar is still asked of 1 or 2 first: Doku stores
their days, and they stay readable while a sign-in is broken. A live tool's "not connected" says nothing about the
stored copy. Call `analytics_sources_list` first: each source's lane and `through` say which it is. Never end an answer on "not
connected" before 1 and 2 have been asked, and never call a source empty without it.

## Say exactly what a number counts

- **Visitors** are counted per day; over several days they are each day's added up, so one person on two days counts
  twice. Never write "different people" or "unique visitors" for more than a day. GA4's users aren't Doku's visitors.
- **Signups** are the site's own event, `{ event: "sign_up" }`. **New customers** (`new_customers`) are customers whose
  first payment fell in the period. **Paying customers** (`paying_customers`) paid in the period, each once: the
  metric behind "400 paying customers a month", not a count of `purchase` events. **Revenue** is only ever payments
  (Stripe, Polar; summed when both are connected) less refunds, before tax wherever the provider recorded it. A
  `purchase` event's value is **purchase value**, what the site reported: never call it, or title its tile, revenue.
- "Then bought" is a funnel, never a join of payments to events.
- AI answers (`ai_mentions`, `ai_citations`, `ai_share_of_voice`, `ai_rank`, by `assistant`, `prompt`, `brand`, against
  the Competitors page) come from Doku's own runs of the tracked prompts. Don't say Doku doesn't collect them; with no
  rows yet, say the runs haven't filled them, not that they're 0.
- Ads and payments come from Doku's syncs of Google Ads, Meta Ads, Stripe and Polar. While `analytics_sources_list` shows the source
  unconnected or without data, don't state spend or revenue. You can still write their tiles; say they fill once the
  sync runs (`syncs.list`, `connectors_list`).
- Say a number's range, its sample, or that a test is still running.

## Before you start

- Call `projects_list`. A project that isn't set up refuses with `setup_unfinished`: read the `onboarding` skill.
- Ask what counts as a conversion for this business and what it's worth. Track what the person will act on.
- Pages are built the way the `landing-page` skill says.

## Reading numbers

`analytics_query` takes up to ten asks in one call; each answer carries its rows, scope, what it ignored and how
fresh each source is. Each ask is flat: its `kind` (metrics when left out) says which fields it takes, and
`analytics_sources_list`' `query` says what each means. Money is in minor units; a percent is a fraction.

- A metrics ask is what a dashboard tile sends: `{ metrics, range, split, filters, interval, compare }`. A site's
  overview is a few of them in one call. Ranges cut at the project's midnight. `compare` says in `applied` which
  dates it used, and the answer states how many days of the earlier period hold data: when that's thin, report the
  coverage, not a rise.
- Its filters are `{ field, op, value }`, a property as `"property:<name>"`; dashboard and insight files keep their
  own `{ dimension, operator, value }`.
- Around a change: `change: "<key from changes_list>"` (or `date: "<YYYY-MM-DD>"`) reads equal windows before and
  after, the change's own day left out, with the usual week-to-week `variation`. Say that day's number too when the
  person might see it as the spike.
- A metric file by name, `{ metric: "signups" }`, answers its `goals`: where it stands, the pace and a status. A goal
  is for the whole project, so ask it without filters. Early in a period, say it's an early read.
- `{ kind: "tile", dashboard, tile }` reads exactly what that tile reads.
- "Did the new page beat the old one?" is a metrics ask over the range both ran, split by `page_version`: a before and
  after, not a controlled test; read `changes_list` for what else moved.
- `explain: true` adds what each answer read. Readings are Production's unless you ask for `sandbox`.

## What changed

Before you explain a jump or a drop, read `changes_list`: Doku's own actions, notes on outside events, and global
changes (Google's ranking updates, AI model releases). Use `changes_create` for something outside Doku that may move the
numbers (a press mention, a sale, a price change, an outage); never for Doku's own actions. Notes are never edited:
delete one with `analytics.changes_delete`.

**Report without verdicts.** Open a "did X cause Y" question with the numbers: before, after, the usual variation, and
what else changed around the same days. Don't open with yes or no, and don't write "brought", "caused", "won", "lost"
or "worked" as Doku's finding. A conclusion is your own reading, said after the numbers, with how sure you are and
what would settle it.

## Start from the events Production receives

Before you declare events or write a funnel, tile or test goal over events, call `analytics_sources_list`: its `events`
are the names Production has received, exactly as sent, with property names, currencies and how often they arrive;
form submissions show as `form_submit:<form>`. `source: "doku"` adds each property's common values. Use names and
values as they are; never guess a name, since a funnel step whose event never arrives reads 0, the same as one nobody
reached. `environment: "sandbox"` shows what your own sandbox received.

## Tracking a conversion on Doku's pages

1. Read `node_modules/@doku/site/docs/events.md` in the sandbox: it matches the installed framework.
2. Declare the event in `doku/analytics/events.ts` with the properties you'll read later and `value: true` if it
   carries a purchase value. An event the site already sends keeps its name and properties. A form needs nothing: its
   submissions are `form_submit`.
3. Track it in a `"use client"` island with `trackFor`. Write until the report is `clean`.
4. Trigger it yourself on your working copy (`links_create` (kind preview)) and read `{ kind: "events" }` with `environment:
"sandbox"` (10 to 15 seconds behind); a refused event shows in `dev_errors_list`. Check each arrives with the right name
   and properties before you publish to Production. A sandbox's numbers are for checking
   tracking, never mixed into Production's.

## Goals, tests and funnels

- A test's goal is the event that decides it, its `goal` in the page's `config.ts`: a declared event, `form_submit`
  or `form_submit:<form>`. The `landing-page` skill covers tests. Read `{ kind: "tests", page }`; report the chance
  each arm beats base and the lift range, not a winner, until its `conditions` say the promotion rule is met. A test
  that ends by its rule shows "Ended by its rule" until you commit the `status` the answer names in `config.ts`.
- A funnel is a file, `doku/analytics/funnels/<name>.ts`: a page view, then a click, then `form_submit`, each step
  with a `label` people read, named as `analytics_sources_list` lists the events. Read it with
  `{ kind: "funnel", funnel: "<name>" }`. A step may match several events; there are no optional steps; `payment` is
  a step reached only through `doku_ref`.
- Doku sets no cookie, so a window past `"1d"` links later steps only through `doku_ref` (a form submit, a payment,
  or an event the customer's server sends with the visit's ref). Don't promise a 30-day funnel over pageviews and
  clicks; `doku check` warns, and you say why. Funnel days are UTC days.
- A text tile can state a funnel's result live (`{ funnel: "signup" }`, `show: "count"` or `"rate"` with a `step`).
  Never type a number into the words.

## Dashboards, metrics and events are code

- A dashboard is a file, `doku/analytics/dashboards/<name>.ts` in the project's sandbox, never a page, an HTML file
  or an artifact. Funnels, metrics (`doku/analytics/metrics/<name>.ts`) and `events.ts` live there too: read and write
  them with `files_get`, `files_set` and `files_update`, never local file tools. The project starts with five
  dashboards; change or delete them like any file. Read `analytics.md` first: widgets, widths, metrics, dimensions.
- Tiles are calls, `stat({ metric: "visitors" })`, read as data: literals only inside them. A metric is a catalog
  metric, an event as `{ event: "sign_up" }`, or one of the project's metric files.
- A goal is a field on a metric file, `goal: { value: 400, per: "month", direction: "up" }`; every stat of that metric
  then shows progress and pace. Never keep goals anywhere else.
- Filter values are matched whole and case counts (`assistant: "chatgpt"`, `channel: "ai"`, `country: "DE"`). Copy
  open values (pages, prompts, campaigns) from an `analytics_query` split or `analytics_sources_list`. An event's own
  property is `{ dimension: { property: "source" }, value: "pricing" }`; a bare `dimension: "source"` is the
  referring domain.
- Write until `doku check` is clean, and read its warnings as well as its errors. A warning that a filter doesn't
  reach a tile means the tile shows the whole: keep it and say so in `display.title`; `unfiltered: true` does that on
  purpose. Put a range every tile shares on the dashboard, not on each tile.
- Write every title, description and label in the language of the project's `market` (`projects_list`) when it
  isn't English.
- A clean report means the files checked, not that you saw them drawn. After writing or changing a dashboard, hand the
  person `links_create` (kind dashboard) with `place: "analytics"` and the dashboard's name, and say what they'll see.

## Sharing a dashboard

`analytics.share_links_create` makes a read-only link for someone outside the workspace. Make one only when the person asks to
share; it emails the workspace's owners, and its address is shown only once, so hand it over. Its description has the
rest: locks, expiry, who may make one. For a lost link, make a new one and revoke the old after asking.

## Campaigns and the customer's own site

- Ads and emails link to Doku's pages with UTM parameters; channels and campaigns come from them and the referrer.
  A segment can match `utm_source` or `utm_campaign` (see the `landing-page` skill).
- Links from Doku's pages to the project's own hosts carry `doku_ref`, which credits a later conversion to the page
  and arm. `tracking_get` lists those hosts; `analytics.tracking_hosts_set` is a live change.
- A site without GA4 (or whose GA4 tag can't be made first-party) gets its web analytics from the Doku tag: hand over
  the exact line `tracking_get` gives, word for word.
- The customer's server sends conversions with `@usedoku/track` and a track key. A person makes the key in Doku's
  Settings; you never see it and never ask for it in chat.
- A tag (in GTM or code) that sends a conversion Doku also sends (`to`) passes Doku's event id on: Google's
  `transaction_id`, the Pixel's `eventID`, from `doku_event_id` or what `track()` answered. The steps are the site's
  `docs/analytics.md`, "One event id".
- The currency, time zone, conversion consent and test versions are `doku.config.ts`'s: change one only on the
  person's yes. A new currency re-reads every amount.
- Doku's numbers and the customer's GA4 and Search Console count the same pages their own ways: read them side by
  side, never added together.
- Doku's pages carry the customer's Google tag (GA4, Google Ads), Meta's Pixel, GTM and other vendors' tags only
  through `doku.config.ts`'s `google`, `meta`, `gtm` and `scripts`, with its `consent` (the site's `docs/config.md`), never in a
  page's JSX. Granting consent, adding a consent banner or a script's consent category is the person's decision:
  ask, never choose it for them.

## Rules

- Changes to ad accounts go through Doku's ad tools: the `ads_*` verbs first (the same on Google Ads and Meta Ads,
  one object per call; loop for more), the platform's own (`google_ads_*`, `meta_ads_*`) for what they don't cover.
  Each is validated, approved at the person's level, recorded. Meta's own ads MCP server, if the person added it, is for Meta-only insight, never changes.
- No verdicts, and never yes or no first on "did X cause Y".
- Route in order: catalog, then SQL, then live.
- While answering a question, don't publish, stage, promote or write anything the person didn't ask for: no build,
  dashboard, note, link or sandbox change to "help". Reading is free; an action needs their word first. Offer it in a
  line after the answer.
- Every refusal has a `fix`. Do what it says.
