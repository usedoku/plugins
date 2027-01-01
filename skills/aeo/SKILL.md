---
name: aeo
description: "How Doku measures a brand in AI assistants' answers: tracked prompts and their daily answers in ChatGPT, Google's AI Overviews and AI Mode, and Gemini; mentions, citations and share of voice against competitors; one-off prompt checks; and the AI crawlers reading the site. Use when a person asks how AI assistants talk about them, which sites answers cite, wants prompts tracked, or asks which AI bots read their pages. Not for Google rankings (seo) or setting up crawler counting (stack)."
---

# AI answers with Doku

What lives where:

- **Tracked prompts** are data: one text in one market, asked every day of each assistant Doku captures in that
  market, on the plan's prompt slots, never credits. Every run is stored with its text, the brands it names in
  order, what it cites and the searches it made.
- **Competitors** are one list the project keeps, each used in the areas chosen for it. AI answers is on from the start
  and has no limit of its own. Brands an answer names are counted against them; brands the
  answers keep offering that aren't competitors yet come back as suggestions.
- **How answers are read.** Doku asks four yes/no questions about each brand named, fixed and the same on every
  project: whether it is offered, the top pick, recommended, and given a drawback. The last two are sentiment. A
  project's extra questions, and its dimensions and topics, which group prompts, live in the site's code and change
  through a sandbox, as the `site` skill says.
- **One-off checks** with `prompts.check` ask the assistants once, untracked, for the workspace's credits. They are
  kept apart and never count in the tracked numbers.
- **AI crawler reads** are counted on every page Doku serves from the first visit, and on the customer's own site
  once the crawler method is set up, which is the `stack` skill's.

## How the work goes

**A question about answers** ("how often does ChatGPT mention us", "who gets recommended instead", "which sites do
answers cite"): `insights_list` first, then `analytics_query` over the `ai_*` metrics (mentions, citations, share of
voice, rank, and the sources answers cite) split by assistant, prompt, brand or cited host, against the project's
competitors. `answers_list` reads the runs themselves: the figures over a window, the sources by share, and the
newest runs with their text. Both read stored runs, free.

**Finding prompts worth tracking:** look at what was checked and picked before you pay for more: it's kept, and free to
read. Draft prompts the way people ask and try the ones you're unsure of with `prompts.check`. Pick the few worth
tracking with `prompts_track`, each with why it matters to this business.

**Tracking prompts:** read the list and slots with `prompts_track` first, propose the list with a line on why each, and
track what the person agrees to. Each tracked prompt runs daily from the next run on; a new one has only a few answers for a while.

**Changing how answers are read:** a new or changed reading is tried in the sandbox on about 20 of Production's
recent answers, free. Promoting it re-reads the last 30 days of answers once, and the trial states that cost before
the person decides.

**Crawlers:** `analytics_query` with `ai_visits`, split by agent, provider, purpose, page or status, says which AI
engines fetched what and what they got back. Which crawlers may read the site is a choice in the site's code and
robots rules; how they're counted is the `stack` skill's.

## Who decides

- **Tracking is the person's list, on their plan's slots.** A request to track a named prompt is the go-ahead: track
  it. A request to track many at once, or prompts you drafted, gets a proposal first: slots are limited, and each
  prompt is measured every day from then on.
- **Credits are the workspace's money.** A `prompts.check` is paid per assistant asked; use it to try drafts or a
  question the project doesn't track, not to re-read a tracked one.
- **Promoting a reading** re-reads 30 days at a stated cost: the person's yes, like any promote.
- **Blocking a crawler is the person's choice.** Search crawlers and live fetches for someone asking an assistant
  bring answers and visits; training crawlers are a separate choice.

## What things mean

- **One answer is one sample.** Assistants answer differently each time. A rate needs many runs; a prompt tracked
  this week has a few, so say counts, not percentages. Never report an answer from your own assistant as what
  assistants say: Doku's runs are the record.
- **Missing is not zero.** A run an assistant didn't answer, or a market it doesn't serve, is missing data, left out
  of the rates. A metric with no rows yet means the runs haven't filled it.
- **Mentioned, offered and cited differ.** Named is any mention; offered is presented as an option, which is what
  visibility counts; cited is a page the answer links. A brand can be named without being offered.
- **Fetched is not cited.** `ai_visits` shows an assistant fetched a page, which is how it gets retrieved for answers;
  citations come only from the tracked runs.

## Rules

- Report from Doku's stored runs, never from your own assistant's answer, which is one sample nobody else can see.
- Track a prompt or stop tracking one only on the person's word.
- Read stored answers before paying for a check, and read a handle with `result_get`, never by asking again, which
  pays again.
- Every refusal has a `fix`: do what it says.
