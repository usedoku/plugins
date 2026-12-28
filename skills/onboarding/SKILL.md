---
name: onboarding
description: Sets up a Doku project and what Doku knows about the product - connecting to Doku, the project for a domain, its guides, market, competitors, first tracked prompts and the person's setup choices. Use when someone wants to get started with Doku, add or set up a project, when Doku says setup is unfinished, or when the product, audience, market or competitors change. Not for the domain, hosting, crawlers or data sources (stack), or for building pages (site).
---

# Set up a Doku project

Setup teaches Doku what the product is, so every later job, yours or another agent's, starts from the same facts.

- **The workspaces** you reach are the ones the person ticked when they signed in. With several, name a project as
  `workspace/project` and pass `workspace` to a call that has no project. To add or remove one, the person signs you
  in to Doku again and ticks the ones you should have: give them the steps in the app you run in. Owners' and editors'
  agents finish setup; a member's agent only reads.
- **A project** is one domain. Its details live in Doku's data, the same for the sandbox and Production: the
  guides, the market (the home market Doku researches), the competitors and the brand's other names. Setup is
  finished once What we sell, Who buys, the market and the competitors are in; Doku's other tools wait until then.
- **Setup choices** live in Doku's data too, each on the person's word: try a sandbox first, payments or ads that
  don't apply, the domain or the data sources left for later.
- **Measurement settings and the pages' languages** live in the site's code (currency, time zone, locales), changed in
  the sandbox like any code (the `site` skill).
- **The status**, Setting up, Sandbox or Ready, says what the project can do now. Every project answer says what it
  means; repeat it rather than your own reading.

## Connect first

If you don't have the Doku tools yet, add Doku's MCP server, or ask the person to. They sign in once, in their browser,
and tick the workspaces you may work in. Someone new to Doku names their workspace first, then approves you; the project is yours to
create next.

If your client can't open that sign-in, sign in with a device code: the `device_authorization_endpoint` in the OAuth
metadata of Doku's authorization server, with the client ID `doku-agent`, the scopes `openid profile email
offline_access`, the MCP server's address as the resource, and `agent` set to your client's short name (such as
`claude-code`, `codex` or `cursor`). Then give the person the link it returns. With `agent`, the page where they
approve you shows your name and logo; without it, only "the Doku agent".

## How the work goes

1. **Find or create the project.** `projects_list`; match the repository's domain, and ask when you can't tell which
   project it is. With none, `projects_create` with the domain from the repository, or ask the person for it.
2. **Read before you ask.** Read the repository and the live site first; ask the person only for what neither says.
   Save each detail as soon as you have it: the person may be watching their setup fill in on Doku's dashboard.
3. **The guides.** `guides_get`: every project has five, and each empty section says what belongs in it. Write what the
   site's own copy, docs, reviews and pictures support with `guides_set`: the product, the customers, how it sounds and
   how its images look. What we sell and Who buys must have content. Then ask the person about the marketing strategy
   (goals, what a customer is worth, what comes first, what they won't do): no site says it.
4. **The market.** `projects_update` with the market and the revision. Then read `tracking_get`'s measuring: when the
   market sells in another currency, or the person works in another time zone, propose the change, and on their yes
   make it in the site's code.
5. **The competitors.** `competitors_set` with each one's name, domains and what you know (why the product wins,
   pricing, weak spots) in notes; with none, an empty list. They start in AI answers alone: leave
   Search, Backlinks and Ads for when the work first needs them. The brand's other names go in `projects_update`'s
   aliases. Later, `competitors.suggest` offers ones Doku saw in AI answers and rankings.
6. **A starter list of prompts.** Once the brand, market and competitors are saved, draft the questions people ask AI
   assistants when they look for what the product does, try a few with `prompts.check`, and propose the list with a
   line on why each. This step never blocks setup.
7. **The offers.** With the details in, `projects_list` or `projects_get` points to `stack_check`, the setup view.
   Tell the person in a line each what the domain and the data sources give, and ask whether to set them up now; the
   `stack` skill sets them up. Record what they choose with `projects_update`.
8. **Then the work.** Offer what fits: a page (`site`), a set of pages (`page-sets`), a form (`forms`), measurement
   (`analytics`), or a growth job.

## Who decides

- **Workspaces are kept apart.** They can belong to different clients: use one's data, guides or learnings in
  another only when the person asks for it.
- **Setup choices are the person's.** Record sandbox, paymentsNotApplicable (with their reason), noAds, domainLater
  and sourcesLater only on their words: each changes what Doku waits for and what their Home shows, so a guess hides
  a gap they meant to close.
- **Accounts are the person's.** They connect each one themselves, from the link a tool gives; you can't sign in for
  them. `connectors_set` only picks what they named.
- **Tracked prompts take plan slots.** Track only the prompts the person approved. With no slots left, say what
  tracking would show and go on.
- **A change to currency or time zone** waits for their yes: it changes how every number is counted from then on.

## What things mean

- **An empty section is an honest answer.** Leave a guide's section empty and say so rather than fill it: every page,
  image and ad made from the guide later repeats what it claims.
- **Left for later isn't done.** The domain or the data sources left for later stay on the project's Home, and
  promoting to Production still waits for them, sandbox or not.
- **Four places, four jobs.** How to work goes in a guide. What's true about the business (a price, a claim, a date) is
  a fact, and a person confirms it. What a test showed, or why something was chosen, is a learning. What happened on a
  day goes on the timeline. A confirmed fact wins over a guide, and a guide over a playbook.

## Rules

- Write from the site's own copy and docs; never invent a claim, a number or a customer quote: Doku's pages and
  answers would repeat it as the brand's own.
