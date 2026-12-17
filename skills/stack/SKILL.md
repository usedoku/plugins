---
name: stack
description: Connects Doku to a project's own site and accounts - the domain through Cloudflare, Vercel or by hand, a new subfolder or subdomain for Doku's pages, how AI crawlers are counted, and the data sources (Search Console, Google Analytics, payments, ads). Use when setup reaches the domain or data sources, someone wants Doku's pages on their domain or to see which AI assistants read their site, or a layer needs attention. Not for building or publishing pages (site) or reading numbers (analytics).
---

# Connect the stack

Doku plugs into the site and accounts the person already has. What there is:

- **Connections**, in Doku's data: the Cloudflare zone or Vercel project that serves the domain, and the data sources
  (Search Console, Google Analytics, Stripe or Polar, Google Ads, Meta Ads and TikTok Ads). The person connects each
  account in Doku; a project uses one of each, picked from its domain.
- **Six layers**, each with its ways, its state and who takes its next step: the domain, Search Console, web
  analytics, crawler analytics, ads and payments. `stack_check` is the setup view of all six; `stack_get` is the
  domain's full view, for planning pages and crawlers.
- **Placements**, in Doku's data, Production only: where a page group is served on the domain, a subfolder or a
  subdomain. The sandbox address needs none of this.
- **The crawler method**, one per project so nothing is counted twice: Cloudflare's analytics, Doku's middleware, or
  off.
- **The person's own site code**: on Vercel, Doku's middleware; on a host Doku doesn't reach, a rewrite; the site's
  robots.txt.

## How the work goes

1. **Read.** `stack_get` for the domain, `stack_check` for every layer.
2. **Say what Doku found** in a line, such as "the site runs on Vercel, with its DNS at Cloudflare", and what's
   already live or verified.
3. **Propose a plan, from Doku's pick.** For each layer, the recommended way with its pros and cons in a sentence
   each, and the other ways possible here; leave out what's unavailable. When the pick needs the person first, a
   connection or a permission, say so and give them the link from its next step.
4. **On their yes, set up only what they agreed to**, one layer's next step at a time:
   - **The domain.** The person connects the host. On Cloudflare Doku sets the domain up itself; on Vercel you add
     Doku's middleware to the site and deploy, as the step says. The domain is done once Doku answers on it.
   - **A new address for pages.** `stack.placements_set` with the host and prefix. Its answer is done, waiting for an
     approval, waiting for Doku's check, or a proposal; by hand, it spells out the record or rewrite to add. Moving a
     group between addresses the project already serves, and a group's first placement at its first promote, are the
     `site` skill's.
   - **Crawlers.** Doku sets the method from the host when it sets the domain up; `stack.crawlers_set` only changes it,
     and only when the person asks about crawlers: a new address for pages leaves it as it is.
   - **Data sources.** The person connects each account from the link in `connectors_list` or the layer's step; when
     a connected account offers choices, ask which, then `connectors_set`.
5. **Check.** `stack_check` again after each change, and after each deploy of the person's site. Tell them what's
   verified, what's waiting, and each step that's theirs.
6. **Point search engines at a subfolder.** Once a group is served in a subfolder, add its sitemap to the site's own
   robots.txt, and its llms.txt as a link under a heading of its own in the site's llms.txt if it has one, in their
   code. On a subdomain Doku answers both itself.

## Who decides

- **The plan is the person's.** Doku's pick is a recommendation; they may prefer a subdomain for campaigns, or to set
  it up by hand. Change nothing before their yes.
- **Anything made at a provider asks first**: a DNS record, a route, a Worker, a key, or taking one back. The answer
  says so; tell them what they'll see (each change as a ticked line they can untick) and give the link. Nothing is
  made until they allow it, whatever the project's settings say. Then `approvals_run` says what ran; a line marked
  yours is yours to do now.
- **Steps marked for the person are theirs**: signing in, approving, their registrar or DNS. You can't connect an
  account for them.
- **Your own changes** in the site's code (the middleware, a rewrite, robots.txt) are yours once they agreed to the
  plan: make them, deploy as the repository does, and check.

## What things mean

- **Live isn't verified.** Live is working as far as Doku knows; verified is Doku's own check passing. Say verified
  only for what `stack_check` verified.
- **Setting the domain up places no pages.** Doku's pages reach the domain only when a group is placed.
- **Standby protects the site's own pages.** A placement where the site already has pages waits on Standby until the
  person has seen what changes; going live hides the site's own pages there.
- **Two places hold the site's code.** Doku's pages are code in the project's sandbox, published and promoted through
  Doku; the middleware, a rewrite and robots.txt are code in the person's own repository, which they deploy. Doku
  checks the second only by asking the domain, so say a change there is done once `stack_check` sees it.

## Rules

- Never ask for a secret in the chat, and never write one into a file, a commit or a message: whoever reads them could
  write to the project. Doku writes its own keys where they belong once the person approves; a track key the person
  makes goes into their site's environment, and the proxy secret only into the rewrite that sends it.
