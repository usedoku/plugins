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
   Save each thing as soon as you have it: the person watches it fill in on Doku's setup page, in the order below, and
   tells you what's off.
3. **What setup waits for, first.** Four things, all from the site:
   - What we sell, in the product guide, and Who buys, in the customers guide (`guides_get`, then `guides_set`).
   - The market: `projects_update` with the market and the revision. Then read `tracking_get`'s measuring: when the
     market sells in another currency, or the person works in another time zone, propose the change, and on their yes
     make it in the site's code.
   - The competitors: `competitors_set` with each one's name, domains and what you know (why the product wins,
     pricing, weak spots) in notes; with none, an empty list. They start in AI answers alone: leave Search, Backlinks
     and Ads for when the work first needs them. The brand's other names go in `projects_update`'s aliases. Later,
     `competitors.suggest` offers ones Doku saw in AI answers and rankings.
4. **The rest of the guides.** Every project has five, and each empty section says what belongs in it. Only the
   marketing strategy waits for the person. How it sounds is in the way the site's copy reads, and how its images look
   is in its pictures and what it says about them: write what you see, and mark what you aren't sure of "To confirm:".
5. **The facts.** `facts_list`, then `facts_set` with what a page or an ad would state as true: prices, what's
   included, guarantees, certificates, places, opening hours. 10 to 30 where the site says that many, each with the
   page it's on. They're only suggested until a person confirms them.
6. **Stop and ask what only the person knows.** Ask here in the conversation, not on a page of the dashboard, and leave
   the steps after this one until they've answered:
   - The marketing strategy: goals, what a customer is worth, what comes first, what they won't do. No site says it.
   - Which facts are right, prices and promises first. Send the ids they say yes to in `confirm`.
   - What was tried or decided before. Save each as a learning (`learnings_set`) with why.
7. **A starter list of prompts.** Draft the questions people ask AI assistants when they look for what the product
   does, try a few with `prompts.check`, and propose the list with a line on why each. This step never blocks setup.
8. **The offers.** With the details in, `projects_list` or `projects_get` points to `stack_check`, the setup view.
   Tell the person in a line each what the domain and the data sources give, and ask whether to set them up now; the
   `stack` skill sets them up. Record what they choose with `projects_update`.
9. **Then the work.** Offer what fits: a page (`site`), a set of pages (`page-sets`), a form (`forms`), measurement
   (`analytics`), or a growth job. What Doku knows goes stale: the tidy-knowledge playbook goes over it about once a
   month.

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
