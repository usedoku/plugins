---
name: ppc
description: "How Doku runs a project's Google Ads, Meta Ads and TikTok Ads: the shared ads verbs, the catalogue for everything else, the permissions that decide what asks a person, spend safety, conversions sent to the ad platforms and URL tags. Use when a person wants to pause, launch, budget, bid on, exclude searches from or tag their ads, asks what their campaigns spend or bring in, or wants conversions counted on an ad platform. Not for site traffic or dashboards (analytics) or organic search (seo)."
---

# Paid ads with Doku

Doku works on the ad accounts the person connected and attached to the project. What lives where:

- **Campaigns, ad groups (Meta's ad sets), ads, budgets, bidding, negatives and URL tags** live in the ad platform,
  not in Doku's code. There is no sandbox for them: a change that runs is live in the account at once.
- **Spend, clicks and the platforms' own conversions** are synced into Doku's Analytics every day, the last 30 days
  read again each time because the platforms restate them.
- **Which conversions go to the platforms** is code: the site's conversions file names each one's destinations, and
  the site's config names the Meta and TikTok pixels. It takes effect at promote, from Production only: a sandbox
  sends Meta and TikTok a test event and Google nothing.
- **The permission for each ad account** (read, ask or allow, with a daily limit) is set by an owner on Doku's Agent
  permissions page, never by you: it is their guard on what agents may spend.

## How the work goes

**Read.** `ads_accounts_list` names the accounts (`account` when a platform has several), then `ads_campaigns_list`,
`ads_ad_groups_list` and `ads_ads_list` give each object's id and state as it is now. Spend, clicks and conversions
come from `analytics_query` (the ads metrics by platform, campaign, ad group or search term). The live reads,
`google_ads.query`, `meta_ads.query` and `tiktok_ads.report_get` through `operations_read`, are for what the sync
doesn't hold: today, a level or breakdown it doesn't keep, or checking a disagreement.

**Find keywords for ads.** `keywords_search` for ads asks Google's own Keyword Planner, free, with bids in the
account's currency. Never compare those bids with another currency's prices. Pick the ones worth using with why, and
say where each would go before you add any: the ad group, the match and the bid.

**Change.** Use an `ads_*` verb when one fits: status, budget, bidding, negatives and URL tags mean the same on every
platform that has them, one object per call, so loop for several. Everything else (creating campaigns, ad groups, ads
and keywords, targeting, device bids, renames, removals, audiences, conversion actions, rules and tests) is a catalogue
operation: describe the job to `operations_search`, then pass the id it gives to `operations_run`. Don't search the
catalogue for what a verb already does; it costs several calls for the same change.

**Block a search.** `ads.search_terms_list` (`operations_read`) gives the searches that spent without a conversion, what
blocks each, the shared negative lists (buckets, like Jobs or Free) and the searches the person keeps. Group what you
propose by bucket: a word on a list holds in every campaign using it. Look before each block with `check: true`: its
answer says which past searches it would have stopped. Say them, and stop for one that converted. When the person says a
search is fine, keep it (`ads.search_terms_set`): never propose a kept one again.

**Answer.** A write answers `done`, `waiting` or `refused`. `check: true` first validates the change at the provider
and previews it without applying anything: use it when the person wants to see a change before it's made.

## Who decides

- **The permission.** Each role has one per ad account. On read, Doku only reads. On ask, a change to ads that run
  waits for a person. On allow it runs at once, and what raises the day's budgets does so only within the daily limit.
  A change to ads that aren't running, such as a new campaign, made paused, never asks; removing always does. Doku
  validates every change with the provider first, so one the provider refuses is never asked.
- **A waiting change has not happened.** Tell the person what waits, in the answer's words, who can answer it and the
  page it links. It waits 7 days, and Doku makes it as soon as it's allowed. `approvals_run` says how it stands and
  what came of it; it starts nothing. Asking for the same change again gives the same request.
- **The person's yes comes before you spend.** A budget, a bid target, turning a campaign on or applying Google's
  recommendations spends money; do it only when they asked for that change. New campaigns are made paused on every
  platform, and turning one on is a separate step the person agrees to.
- **Whose ads to follow is the person's choice.** Doku reads a competitor's ads only once it's chosen for Ads, in a few
  places a project. With nobody chosen, propose who and why, and choose them once the person agrees.
- **Removal is for good.** Before removing, or before a change that touches many objects at once, say what it will
  touch and ask, even when the request sounds clear. Pausing is the reversible way to stop spend.

## What things mean

- **Money.** The verbs take amounts in the account's currency, in major units (35.5 for 35.50). Analytics answers
  and live reads give minor units, and each account keeps its own currency: compare platforms side by side, never
  added together.
- **A platform's conversions are its own attribution.** Each platform credits conversions by its own windows and
  models; Doku's conversions count what happened on the site. Report them beside each other, named for what they are.
- **Landing-page costs need tagged links.** Doku shares a campaign's spend across the pages its paid visits landed
  on only when the links carry a paid `utm_medium` (cpc, ppc, paid) and a `utm_campaign` equal to the campaign's name
  on the platform; spend with no matching visit shows as Unmatched. Doku reads `gclid`, `fbclid` and `ttclid` on its
  own, so the tags are only for this attribution and other tools.
- **Conversions to Google Ads.** Doku sends each conversion bound for Google to the conversion action of its name in
  every attached account, and never creates or changes one itself: you create it with
  `google_ads.conversion_action_create`, source webpage, or source upload for a qualified or closed lead, which
  Google refuses on a Website action; or pin an existing action in the conversion's code. Doku binds conversions
  to actions at each promote and each sync, and the Inbox lists what one still needs, so a conversion added in code
  counts on Google only once its action exists and the next promote or sync has bound it.
- **Conversions to Meta and TikTok.** Doku sends them from its server to the Meta dataset or TikTok pixel the site's
  config names, through an attached ad account that can use it. A conversion of kind custom counts on Meta through a
  custom conversion of the same name, which you create with `meta_ads.custom_conversion_create`.
- **One event, one id.** A tag that sends a conversion Doku also sends must pass Doku's event id, or the platform
  counts it twice; the `analytics` skill has the steps.

## Rules

- Change ad accounts only through Doku's tools: they validate with the provider, apply your permissions and record
  each change. Meta's own ads server, if the person added it, is for Meta-only insight, never changes.
- Report what waits as waiting, never as done: nothing has changed in the account until the person approves.
- Ask before any change nobody asked for, and before anything that spends or removes.
- Read spend and results from Analytics before the live reads; a live read's "not connected" says nothing about the
  stored copy.
- Every refusal has a `fix`: do what it says.
