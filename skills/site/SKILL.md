---
name: site
description: How a Doku site's code changes, from the sandbox to Production, and its one-off pages, segments, A/B tests, redirects and where page groups are served. Use when a person wants a landing page or another single page made or changed, wants to see it first, put it live, roll it back, test two versions, redirect an address or move where pages live. Not for collections and the pages made from their items (page-sets), forms (forms), or connecting a domain (stack).
---

# The site

A Doku site is code in git. You change it in your sandbox, a private copy on a session branch of your own with a
dev server. Production is the main branch, and only a promote changes it.

- **Pages are code.** A page is a folder; its first folder is its page group, and its address is where the group is
  served plus its route. Its config (`config.ts`) holds its title, segments, tests and crawler rules: who sees what
  is code, changed with a commit. The dashboard shows them read-only, and no tool changes them.
- **Redirects between the project's own pages are code**, in the same commit as the rename or removal.
- **Redirects from a host** (an old domain, an old site's addresses) **and placements** (where each page group is
  served: host and path) **are settings**, per environment. In your sandbox they apply at once.
- A collection's items and a form's submissions are data: the `page-sets` and `forms` skills. Several pages of one
  shape (one per city, product or integration) are a collection, not page folders copied from one template: only
  then can they be listed, searched, edited as data and copied to Production as items.

A publish builds one commit in a fresh container and runs every check. Three things can be shown, each with its
own link:

- **Working copy**: your files right now, live in the person's dashboard with no build.
- **Sandbox site**: your last build published to your sandbox, for someone outside the project.
- **Snapshot**: one build at its own address, which never changes. A Production build is promoted as one.

## How the work goes

1. Open the sandbox with `sandbox_set`. Read the framework docs it points to before writing: they match the
   version this site uses, so they win over what you remember. Look at the pages and components already there.
2. Before the project's first page, set the theme's colours, fonts and corners from the customer's own site, and show
   the person: a page is theirs by its look before anyone reads it.
3. Write a first version straight away (`files_set`), then grow it a section at a time: nothing shows the person
   until your first write. Keep writing until the report is clean. Send `links_create` (kind dashboard) after the
   first clean version and after each change they asked for.
4. Run Doku's site check through `commands_run` (its description names it): it is everything a publish would refuse.
   Commit with a message that says what changed and why.
5. For someone without a login: `builds_publish` to your sandbox, follow it with `builds_get`, then
   `links_create` (kind share).
6. When the person asks for it live: merge main if it moved (`sandbox.update`), `builds_publish` to Production with
   a title they will read, follow it with `builds_get`, and tell them it waits for them, with its review link.
7. If a live build is wrong, `builds_rollback` goes back to an earlier one. It adds a revert commit, so main moves.

**When main moves.** A Production build is like a pull request into main: Promote merges it only while it contains
main as it is now. Once another build goes live, or Production rolls back, a staged build is "Out of date". Merge
main with `sandbox.update`, publish again, and tell the person which build to promote.

**Tests and segments.** Declare the segment or test in the page's config, with the event that decides it as its
goal, and branch on it in the page. `links_create` (kind visitor) shows each version as a visitor gets it. Starting,
pausing and ending a test are all commits, published and promoted like any change; undo is a revert. Read a running
test with `analytics_query` (kind tests).

**Redirects and placements.** `stack.redirects_list` shows every redirect, each marked code or setting.
`stack.redirects_update` adds one from a host; `stack.placements_set` moves a page group, and the old address keeps
redirecting.

## Who decides

- **What goes live is the person's.** Publish to Production only when they ask for it. Promote is theirs, from
  the Inbox on the project's Home, where builds, content drafts and your requests wait in one place. Call `builds_promote` only when they ask you to and your permissions let you put changes live.
- **Which build.** A newer Production publish from your branch replaces your older one still waiting. Builds from
  other branches wait beside yours: when several wait, say which one to promote and why.
- **Where pages live.** A page group's first promote needs its placement: ask the person where the group goes. A
  new group means a new placement, so put a page in an existing group unless they want a new place.
- **Where the site is served, in Production**, follows your permission to change the domain and addresses, which asks
  by default. Where it asks, the change waits as a request for 7 days and Doku makes it once it's allowed: tell the
  person what waits and where they answer.

## What things mean

- **`pending`** in a write report means a check hasn't finished. It is not a pass.
- **Fast path.** A commit that changes only rules (a segment's rule, a test's split, status, goal or end, crawler
  rules, redirects in code) skips the render and is live in seconds once promoted. It is compared with the live
  build, so a rule change stacked on a waiting full build is a full build too: keep a rule change in its own commit
  when it should be fast. A new segment, a new arm or a title is a full build.
- **An emergency stop is a commit** through the fast path: there is no switch outside code.
- **"Ended by its rule".** A test's end date or significance rule fired: visitors already get the outcome while the
  config still says running. Set the status it names in code and publish, so code says what visitors get.
- **An old domain's redirects answer only once that domain is attached to the project**, which the person does in
  Settings.

## Rules

- The person decides what goes live: show them your Working copy first, and never promote around the gate, because
  Production is their customers' site.
- Before writing, read the guides for it (`guides_get` with work), and write from them, the confirmed facts and what the
  person told you. Don't invent prices, reviews, numbers or logos,
  or copy another site's words: the page speaks for the person in public.
- Before you ask for an image, upload one or make one, look in `media.list` for one the project already has. Never
  show a generated picture as the real product, a customer or someone on the team: visitors take it for a photo.
- Save early and show the person as you go: they follow your Working copy, not your messages.
- Resolve a conflict keeping both sides' work: main's side is already live, so dropping it undoes someone's change.
