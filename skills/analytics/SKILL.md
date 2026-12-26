---
name: analytics
description: "Reads a Doku project's numbers and what they mean, finds what to work on, and sets up measurement as code: events, conversions, goals, funnels, dashboards. Use when a person asks how a page or campaign is doing, where visitors come from, what converts, about revenue or spend, why a number moved, or wants an event, funnel or dashboard. A dashboard is a file in the project's code, never a page, an HTML file or an artifact. Not for changing ads (ppc), tracking keywords (seo) or prompts (aeo)."
---

# Analytics

Doku measures every page it serves without cookies, stores what the project's connected sources sync, and reads it all
through one catalog. The area holds three kinds of things:

- **Code**, in the project's sandbox, reaching Production only by publish and promote (the `site` skill): declared
  events, metric files (a goal is a field on one), funnels, dashboards, insights, and the site config's currency, time
  zone, conversion consent and outside tags. Doku's file tools reach it; a local folder isn't the project.
- **Settings**, live at once: the project's own hosts, connected sources, and project keys.
- **Data**: the events Doku records, the days Search Console, GA4, ad platforms and payment providers synced, tracked
  AI answers, change notes, insight results, Inbox items and share links.

Each environment has its own data. Readings are Production's unless you ask for the sandbox, whose events are test data
from your working copy and never belong in Production's numbers.

## How the work goes

**Reading a number.**

1. `analytics_sources_list`: what's connected, how far each source goes (`through`), the events as received, and
   what each metric means.
2. `analytics_query`, several asks in one call: the numbers the dashboards show.
3. `analytics_sql_run`, for what the catalog has no metric for.
4. Last, a live read from the catalogue (`ga4.query`, `search_console.query`, `google_ads.query`, `meta_ads.query`,
   `stripe.query`, `polar.query`): only for today, days past `through`, or a dimension the sync doesn't keep.

**What to work on.** Start at `insights_list` and `insights_get`: what the project's insights found, problems and
opportunities, each finding with when it first appeared and its next step. `inbox_list` holds what waits for a person. When the question spans channels, add the worst groups
of `audit_findings_list` (the `seo` skill covers the audit). Don't recompute what an insight holds; a new recurring
check is a new insight file.

**Why a number moved.** Read `changes_list` first (Doku's publishes, promotes and tests, notes on outside events,
search engine updates and model releases), then compare around the change with `analytics_query`. Something outside
Doku the person tells you about (a launch, a price change) goes to `changes_create`, which is the whole note.

**Measurement as code.**

1. Take event names and properties from `analytics_sources_list`, as Production receives them.
2. Write the event, metric, funnel, dashboard or insight in the sandbox with the `site` skill's workflow and the site's
   analytics docs. Write until the checks are clean, and read the warnings too: a warning usually means a tile shows
   something other than you meant.
3. Prove it in the sandbox: trigger each event on your working copy (`links_create` kind preview), then read
   `analytics_query` kind events there; `dev_errors_list` names an event the code refused. Open a new insight with
   `insights_get` on the sandbox.
4. Hand the person `links_create` kind dashboard and say what they'll see.
5. Production gets it with the next publish and promote.

**The customer's own site and server.** Links from Doku's pages to the project's own hosts carry the visit's ref, so a
conversion there is credited to the page and version it came from. A site without GA4 measures with the Doku tag,
the exact line `tracking_get` gives. The customer's server sends conversions with a project key (`events:write`), or an
agent whose person may manage the project records one with `analytics.events_create`. Either way the event is declared in Production first.

## Who decides

- Reading is free. While answering a question, write nothing the person didn't ask for (no dashboard, note, link,
  insight or sandbox change "to help"); offer it in a line after the answer.
- The project's own hosts change Production at once (`analytics.tracking_hosts_set`): only on the person's yes.
- Currency, time zone, conversion consent, a consent banner and what an outside tag waits for are the person's:
  consent is a legal choice, and a new currency re-reads every amount.
- A person connects sources in Doku. `stack.keys_create` makes a sandbox key you see, or has a Production key placed
  unseen once the person approves; never ask for a key in chat: it's a secret.
- A share link publishes Production's data to anyone with the address: only when the person asks.

## What things mean

- **No cookie.** A visitor is one person on one day: over several days visitors add up and one person counts twice,
  so never call them unique or different people. For the same reason a funnel links steps past a day only through the
  ref a form, payment or server event carries; don't promise a 30-day funnel over views and clicks.
- **Stored outlives live.** Synced days stay readable while a sign-in is broken. A live read's "not connected" says
  nothing about the stored copy; check `through` before calling a source empty.
- **Names are exact.** A funnel step or tile on an event that never arrives reads 0, the same as one nobody reached.
- **Revenue is payments**, from a connected payment provider, less refunds. A purchase event's value is what the site
  reported: purchase value, never revenue, in an answer or a tile's title.
- **Other tools count their own way.** GA4 and Search Console count the same pages differently: side by side, never
  added.
- **Checked isn't seen.** Clean checks mean valid files, not that anyone saw them drawn.

## Rules

- Stored data first: catalog, then SQL, then live. It's what the dashboards show, it's cheap, and it survives a broken
  sign-in.
- Numbers before conclusions. On "did X cause Y", give before, after, the usual variation and what else changed, and
  never open with yes or no: a before and after can't show cause. Your own reading comes after, with how sure you are.
- Measurement lives in the project's code. A dashboard, funnel or goal kept anywhere else (an artifact, a page, a
  document) isn't checked, versioned or shown in Doku, and goes stale.
- Don't say tracking works until you've seen the event arrive with the right name and properties: a wrong name fails
  silently.
- Say numbers in the words `analytics_sources_list`'s meanings use, so a word means the same count everywhere.
