---
name: stack
description: Plan and set up how a project's pages reach its own domain and how the AI assistants and crawlers reading its site are counted, through Cloudflare, Vercel or by hand. Use when onboarding reaches the domain, when a person wants Doku's pages on their domain, a subfolder or a subdomain, wants to see which AI assistants read their site, or wants to change either.
---

# Set up the stack

Two layers connect Doku to the site the person already runs:

- **Pages**: Doku's pages on their own domain, in a subfolder (such as `/blog`) or on a subdomain (such as `go.` before their domain).
- **Crawlers**: which AI assistants, AI crawlers and search engines read their whole site, and which pages.

Conversions on their own site wait until the person needs them; the `tracking` skill covers those.

Who does what: the person connects what their site runs on, Vercel or Cloudflare, in Doku, or chooses to set it
up by hand. The connected host does all the work. On Cloudflare Doku sets the domain up itself; on Vercel you add
Doku's middleware to the site once and deploy, which the domain layer's next step spells out. The domain is done once
Doku answers on it (`stack_check` checks); web and crawler analytics, and on Vercel placements, wait until then. You
plan with the person in this chat and make your own changes in their code. Doku makes its changes at the provider
once the person approves them, and verifies each part.

## 1. Read the stack

Call `stack_get` with the project's slug. It gives you:

- `found`: where the domain runs, where its DNS is, and whether Cloudflare proxies it. It's null while Doku looks;
  call `stack_get` again in a minute.
- `connections`: Cloudflare and Vercel, each with what the stack check found it doing (`roles`), the account
  attached (`account`, `resourceName`), your `level` on it, and what its sign-in doesn't allow (`lacks`).
- `pages` and `crawlers`: every way, with how it works (`explain`), its `pros` and `cons`, whether it's Doku's pick
  (`recommended`), how it stands (`status`), and the `next` step: who takes it (`doku`, `agent` or `person`), what it
  is, and a link for the person.
- `pages.groups`: the page groups a Production build has, the only ones you can place. `pages.next`: what comes first
  when there's none yet. What's served on the domain, or on its way there, is `stack.placements_list`'s.
- `crawlers.method`: the project's one crawler method, so nothing is counted twice.

| Status             | What it means                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `available`        | Possible now; `next` says how                                                                                                   |
| `needs-connection` | The person connects the host in Doku; with an account connected, `connectors_set` picks its zone or project, as the person says |
| `needs-permission` | The person reconnects and allows what `missing` names                                                                           |
| `not-on-plan`      | The provider's plan doesn't include it                                                                                          |
| `unavailable`      | Not possible on this stack; `reason` says why. Don't offer it                                                                   |
| `setting-up`       | On its way; `step` says what it waits for                                                                                       |
| `live`             | Working; Doku hasn't confirmed it yet                                                                                           |
| `verified`         | Working, and Doku checked it                                                                                                    |
| `failed`           | It stopped; `reason` says why and `next` how to fix it                                                                          |

## 2. Say what Doku found

Tell the person in a line, such as "the site runs on Vercel, with its DNS at Cloudflare", and what's already live
or verified.

## 3. Propose a plan, starting from Doku's pick

For each layer, propose the way Doku recommends, with its pros and cons in a sentence each, and name the other ways
that are possible here. Leave out what's `unavailable`. If the pick needs the person first, a connection or a
permission, say so and give them the link from `next`.

Doku picks a subfolder where the site's host allows one, since it builds the main domain's search authority, else a
subdomain, and Cloudflare when it proxies the domain. Crawler counting follows the host: Cloudflare's analytics on
Cloudflare, Doku's middleware on Vercel. On a host Doku doesn't connect to, `stack_check` puts Cloudflare in front
first. The person may prefer
another, such as a subdomain for campaigns. It's their call.

Get their yes before you change anything, and set up only what they agreed to.

Setup places nothing: Doku's pages go on the domain at a page group's first promote, as a placement.

## 4. Set it up

**Pages.** Call `stack.placements_set` with the page group, the host and the prefix (`/` for a whole subdomain). A
group that isn't placed yet takes its first placement the same way. The answer is one of:

- **Done, live now**: a move between hosts the project already serves.
- **Waiting for the person's approval** (`approval`): Doku, or you, make something at a provider for it. It lists
  each change as a line, with who makes it, and links the approval page. See section 5.
- **Waiting, not moved yet** (`pending`): on its way. Doku checks the address for up to an hour and moves the group
  once it answers through Doku. `pending.plan` is what Doku made through the connected account. With
  `pending.byHand`, no connected account reaches the site, and the answer's summary spells out what to add:
  - a subdomain: a CNAME from the name to Doku's edge, which the person adds where their DNS is;
  - a subfolder: a rewrite of the path and everything under it to the project's origin host, with Doku's headers.
    `pending.rewrite` holds the origin label and the proxy secret (null when your person can't see it; an owner or
    editor sees it on the domain step). Add it yourself if you have the site's code or server config, or give the
    person the snippet.
- **Proposed** (`proposal`): a change that makes nothing at a provider, where the project doesn't let agents change
  where the site is served. An owner or editor applies it in one click from Waiting for you; tell them. Anything
  made at a provider asks on the approval page instead, whatever that setting says.

A group's first promote needs a placement: propose one that fits it, a subfolder or a subdomain, and the person
approves it on Domain. Placing a group at a placement with no pages links it; `unlink: true` sends it back to its Doku
address. A placement where the site has its own pages is on Standby (`pages.addresses`): once the person has
seen what changes on Domain, `switchTo: "live"`.

On Vercel a subfolder goes through Doku's middleware: Doku adds the path to the settings it keeps on the Vercel
project, and the deployed middleware answers it within a minute, with nothing for you to add. Where a Cloudflare zone
could serve it too, pass `via: "cloudflare"` to `stack.placements_set` for a Worker route instead. The approval page
names which one before the person allows it.

To take away an old address a group left, still redirecting or not, call `stack.placements_set` with that address and
`remove: true`. It goes at once, or asks first when something at a provider goes with it. Each removal takes back
only what was made for its own address: its Worker route and records, with Doku's Worker on the zone when that's
its last route, or its path in Doku's settings on Vercel. Removing several addresses back to back is fine; each approval lists only its own, and
asking again for one already waiting on the approval page is refused until the person answers.

**Crawlers.** Doku sets the method from the host when it sets the domain up. Call `stack.crawlers_set` only to change it,
one method at a time:

- `cloudflare`: Doku reads Cloudflare's analytics every 15 minutes, with up to a month of history. Nothing changes
  at Cloudflare, so it's done at once.
- `middleware`: on Vercel, Doku's own middleware, whose key Doku already keeps on the project. Elsewhere, with the
  app's `framework` (`next` or `express`) and, on a Cloudflare Worker, `worker` set to its name: once the person
  approves, Doku writes `DOKU_TRACK_KEY` as the Worker's secret. Nobody sees the key. The answer has the snippet
  (`snippet.code`): add it to the app, add `@usedoku/track` as a dependency, and deploy. Where Doku can't write the key,
  the person makes a Production track key on the project's Data sources settings and sets it as `DOKU_TRACK_KEY` in
  the site's environment; never ask them to paste it to you.
- `off`: stops counting, taking back what Doku made for it (asking first when that's at a provider).

Switching to `cloudflare` takes back the middleware's `DOKU_TRACK_KEY` (its key is revoked); then take the middleware
out of the app's code and deploy.

## 5. Approvals

Every change made at a provider for the project (a DNS record, a name on Doku's edge, a Worker route,
`DOKU_TRACK_KEY`, or taking any of them back) asks the person first, whatever the
project's "Agents can change where the site is served" says. When an answer says so, tell them what
they'll see: each change as a ticked line, which they can untick, and the link (`stop.url`). Some clients open it
for them. Nothing is made until they allow it, and the request lapses after 15 minutes. While it waits, `stack_get`
shows the way as `setting-up` with the approval page as the person's next step.

Then call `approvals_run` with the `invocation`:

- `approval_pending`: they haven't answered yet. Wait, then call it again.
- `approval_denied`: they denied it, or unticked every line. Don't ask again unless they want it.
- `approval_expired`: nobody answered in time. Call the same tool again if they still want it.
- `unavailable` while Doku is still making it at the provider (a key): call it again in a few seconds.
- Otherwise Doku made the change once they allowed it. `ran` lists the lines that ran and `skipped` the ones they
  unticked, each left as it is; `outcome` says what came of it, or `failure` why it didn't go through. A line that's
  yours (`who: "agent"`) is yours to do now.

Moving a group between hosts the project already serves changes nothing at a provider, so it doesn't ask; it
follows the project's "Agents can change where the site is served".

## 6. Check, then say what's verified

Call `stack_check`: the setup view, with the project's status and all six layers (domain, Search Console, web
analytics, crawler analytics, ads, payments), each with its state, ways, next step and the person's steps. It runs Doku's
check of each address now and looks for crawler rows from the last day, so call it again to re-check, such as after you
deploy Doku's middleware; the middleware's crawler count waits for a crawler's visit. Tell the person what's verified and what's waiting, with each step that's
theirs.

## 7. Tell search engines and agents

Once a group is served, its `sitemap.xml` and `llms.txt` are at its address (host and prefix, in
`stack.placements_list`), such as `/blog/sitemap.xml` on their domain. Doku makes them from what's live, so they never
need updating.

- On a subfolder, the site's own `robots.txt` is the person's: add `Sitemap: <the sitemap's address>` to it, in their
  code, and deploy. If the site has its own `llms.txt` at the root, add the group's as a link under a heading of its
  own. Where Doku serves a domain's root (a subdomain), it answers `robots.txt` itself.

## Setting it up by hand

When the person chose manual setup, or Doku can't reach their DNS or server, write out exactly what to add:

- **A subdomain:** a CNAME from the name, such as `go`, to Doku's edge, where their DNS is managed. The project's
  domain step in Doku shows the exact record.
- **A subfolder:** a rewrite of the path, and everything under it, to the project's origin host with Doku's headers,
  on their server or in their app's config (nginx, Next.js middleware, Vercel's rewrites). `stack.placements_set`'s answer
  has every field; the domain step's "Add it yourself" shows the same as a snippet. If you have the repository, you
  can add it there.
- **Crawlers:** the middleware, as above: `stack.crawlers_set` with `middleware` gives the snippet, and the person sets
  `DOKU_TRACK_KEY` from the Data sources settings. On a stack that isn't Next.js or Express, set the same method and
  post to the crawler events API that `stack_check`'s crawler layer describes.

Doku checks each address and says when it's verified.

## Secrets

Never ask for a secret in the chat, and never write one into a file, a commit or a message. Doku writes its own
keys where they belong once the person approves. A track key the person makes goes into their app's environment;
the project's proxy secret, when an answer carries it, goes only into the rule or rewrite that sends it.

## If something refuses

Every refusal has a `fix`. Do what it says, and tell the person when it's theirs to do.
