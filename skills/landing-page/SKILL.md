---
name: landing-page
description: Build, preview and publish a landing page with Doku, and test versions of it. Use when a person asks for a landing page, a page for an ad campaign, or a change to a page Doku serves, or wants to A/B test one.
---

# Build and publish a landing page

Doku serves the pages it builds on the customer's domain, or on the project's own address until a domain is
attached. You write the page in a sandbox, a private copy of the project's site with a dev server. A publish builds
your commit in a fresh container, runs every check, and puts it live in your sandbox or stages it for Production.

## Before you start

- Call `projects_list`. A project that isn't set up refuses with `setup_unfinished`: read the `onboarding`
  skill first.
- Call `documents_get` and read the marketing document. The page speaks to its `Audience` in its `Voice`, and makes
  no claim the document doesn't back.
- Ask what the page is for if you can't tell: the offer, who arrives (an ad, an email, search), and the one thing a
  visitor should do.

## The tools

| Tool                                               | What it's for                                                       |
| -------------------------------------------------- | ------------------------------------------------------------------- |
| `sandbox_set`, `sandbox_get`                       | Start the sandbox. Poll `sandbox_get` while it says `starting`      |
| `files_get`, `files_set`, `files_update`           | Read and change files. Every write returns what it caused           |
| `dev_errors_list`, `sandbox.dev_logs_list`         | The checks a write left `pending`, and the dev server's output      |
| `commands_run`                                     | Run commands in the sandbox: git and Doku's site check              |
| `links_create` (kind preview)                      | A one-time link to your Working copy, to look at the page yourself  |
| `links_create` (kind dashboard)                    | Show the person your Working copy in the dashboard, with no build   |
| `builds_publish`, `builds_get`                     | Build a commit, to your sandbox or staged for Production            |
| `links_create` (kind share)                        | A 7-day link to a Snapshot or the Sandbox site, for someone outside |
| `builds_promote`, `builds_list`, `builds_rollback` | Make a staged build live, list builds, go back to an earlier one    |
| `links_create` (kind visitor)                      | A page as a visitor gets it, or with a segment or variant forced    |
| `stack.redirects_list`, `stack.redirects_update`   | Every redirect, and those that start from a host                    |
| `stack.placements_list`, `stack.placements_set`    | Where each page group is served, and moving one                     |
| `analytics_query` with `{ kind: "tests" }`         | How each arm of a test is doing                                     |

## The workflow

### 1. Open the sandbox and read the framework's docs

Call `sandbox_set`. It clones the project, restores any unsaved work and starts the dev server on a session
branch of its own. The sandbox sleeps after 5 minutes without work, with the work saved; when a tool says it's
asleep, call `sandbox_set` again. Then read the instructions file at the site's root and the index of `node_modules/@doku/site/docs/` with `files_get` (and
`docs/files.md` before adding a logo, image, font or document), and
the pages it lists. Those docs match the framework version this site uses, so they win over anything
you remember. Look at the pages already there before adding one, and reuse what's in `components/`.

### 2. Write the page

A page is a folder under `pages/`, and the first folder is its page group: `pages/lp/spring-sale/page.tsx` is the
route `/spring-sale` in the group `lp`. Its address is where the group is served plus the route: `/lp/spring-sale`
in your sandbox, and wherever the group is placed in Production (`stack.placements_list`). Put landing pages in an
existing group unless the person wants a new place for them.

**Save early, in small steps.** The person watches your sandbox in the Doku dashboard: each clean edit shows there
within a second, before any build, and nothing shows until your first write. So write a first version of the page
straight away, its `page.tsx` with the headline and one section and its `config.ts`, then grow it a section, a
component or the styles at a time. Don't hold styles, components, collections and the page back for one large write.

Write with `files_set`, a few files at once when they belong together. Every write answers with a report for
that edit:

- `clean`: the page compiles, type-checks and renders in every declared combination.
- `errors`: fix what it names, at the line it names.
- `pending`: a check hasn't finished. **It is not a pass.** A write already waits up to 8 seconds for its checks
  (`waitMs`); call `dev_errors_list` with `waitMs` before you move on.

Keep going until the report is `clean`. Use `links_create` (kind preview) to look at the page yourself, and check it on a narrow
screen too. It works once and expires in minutes, so never send it to the person.

**Show the person as you go.** Their dashboard shows your sandbox live from the dev server, with no build: call
`links_create` (kind dashboard) with `place: "page"` and the page's code (`lp/spring-sale`) and send them the link after the first
clean version, and again after each change they asked for. If it says your sandbox is asleep, open it first.

### 3. Check and commit

Run Doku's site check with `commands_run`, whose description names it: it is everything a publish would refuse. Then commit through
`commands_run`, with a message that says what the page is for. If `main` has moved (`sandbox_set`,
`sandbox_get` and `builds_publish` say so, naming what went live), call `sandbox.update` first.

### 4. A link for someone outside the project

The person working with you already sees the page in their dashboard. When someone without a login should see it,
such as a client, call `builds_publish` with `environment: "sandbox"`, then `builds_get` with `waitMs: 45000` until
it's live: it waits for the build, so never sleep between calls (`commands_run` refuses a bare `sleep`). Then call
`links_create` (kind share) with the build's `deployment` and the page's address as `path` (`/lp/spring-sale`). It opens that build
for 7 days, so it stays as it is while you keep working. Ask the person whether it's right before Production.

### 5. Publish to Production

Only when the person asks for it: every Production build waits for them, so never publish there on your own after a
sandbox publish. Call `builds_publish` with `environment: "production"` and a `title` the person reads before promoting (at most 60
characters, plain words, such as "Launch page with a waitlist"; `message` stays the full commit message), then
`builds_get`. One publish per commit: if a `builds_publish` call times out, it has
usually started, so call `builds_list` and give the build a minute to appear before publishing again (a repeat of
the same commit answers with the build already under way). A newer publish from your branch replaces your build still
waiting in the queue at once, and your staged one once the newer is staged. A finished build is staged at its own
review address, which `builds_get` gives. That is the link to send: a build is a durable snapshot, so it never
changes under the person. `links_create` (kind share) with the build's `deployment` and the page's `path` opens it for them for 7
days.

Making it live is the promote gate, and it is the person's: they promote in the Doku dashboard, from Waiting for you.
Tell them the build waits there, with the link `builds_publish` gives, and which build to promote. Call `builds_promote` only when
they ask you to and the project lets agents promote; when it doesn't, `builds_publish` says so, and you don't offer to.

A page group's first promote needs its placement: where the group lives, as `{ group, host, prefix }`, such as
`{ "group": "lp", "host": "<host>", "prefix": "/lp" }`. Use the host the refusal or the response names, and
ask the person where the group should live if they haven't said. Later promotes keep it.

If a live build is wrong, `builds_rollback` to the one before it, with the same gate. It adds a revert commit, which
moves `main`, so merge `main` before your next publish.

### When `main` moves

A Production build is like a pull request into `main`: Promote merges it only while it contains `main` as it is
now. When someone else's build goes live, or Production is rolled back, yours is "Out of date" in Waiting for you
and can't be promoted; `builds_get` says so, with who promoted what. A Production `builds_publish` from a branch that
doesn't contain `main` is refused before anything builds.

1. Call `sandbox.update`. Clean, it says which builds it brought in: publish again.
2. Conflicted, the branch is left mid-merge, as git leaves it, and the answer lists each file, both sides of each
   conflict and who made `main`'s side (person, agent, build). Read each file and write it resolved, keeping both
   people's work: `main`'s side is live. Never take one side wholesale. Then
   stage every file and finish the merge commit through `commands_run`, and publish again.
3. Tell the person which build to promote (the new one) and that the out-of-date one can be declined.

Your own promoted work is in `main`'s history (a promote is a merge commit), so merging `main` after your own
promote is clean.

## Waiting for you

The person reviews everything that waits for them in one place, Waiting for you on the project's Home in the Doku
dashboard, with a badge in the sidebar:

- **Builds** waiting for Promote: who made each, what it changes in plain words ("New page: lp/pricing", "Routing on
  lp/welcome", with a "Fast path" mark when it took one), its review link, Promote or Decline.
- **Content**: collections with drafts waiting for Publish.
- **Where the site is served**: your proposals to move a group or add a redirect from a host, with your why, Apply
  or Dismiss.

A newer Production build from your branch replaces the one of yours still waiting ("Replaced"), so only your
newest waits. Builds from other people's branches wait beside yours; once one goes live, the others are "Out of
date" until their agents merge `main` and publish again. When several wait, tell the person which one to promote
and why. Members see Waiting for you but can't act on it: an owner or editor promotes.

The dashboard shows routing, tests and redirects read-only. Every change is yours, in code.

## Testing versions of a page

A page's segments and tests live in its `config.ts`, beside `page.tsx`, which branches on them in one file. The
framework's `config.md` and `variants.md` show how. There is no routing tool: who sees what is code, changed with
a commit.

1. Declare the segment or the test in `config.ts`, with the event that decides it as its `goal`, and branch on it
   in `page.tsx`. `links_create` (kind visitor) with `variant` or `segment` shows each version as a visitor would.
2. Start it with `status: "running"`, commit and publish. A change to a `config.ts` that touches only its rules
   (a segment's `when`, a test's `split`, `status`, `goal`, `endsAt`, `stopWhenSignificant`, crawler rules) takes
   the fast path: live in seconds, in Production still behind `builds_promote`. `builds_get` says when it did, and the
   person sees the build marked "Fast path". The fast path compares with the live build, so a rule change
   staged on top of a waiting full build is a full build too. A new segment, a new arm or a title is a full build; keep a rule change
   in its own commit when you want it fast.
3. Read `analytics_query` with `{ kind: "tests", page }` once visitors arrive. Don't call a winner early: the response gives the
   chance each arm beats base and how long the test has run, against the conditions for promoting it.
4. Stop or end a test the same way: `status: "paused"`, or `status: "ended"` with `winner: "b"`, committed and
   published. Undo is reverting the commit. There's no switch outside code: an emergency stop (a test, a segment
   with `off: true`, a crawler in `crawlers.blocked`) is a commit through the fast path.

A test's `endsAt` and `stopWhenSignificant` are rules the platform evaluates. When one fires, visitors get the
outcome at once (the winner, or base when `endsAt` passed) while `config.ts` still says the test runs.
`builds_get` and the tests' answer then say which rule fired, and the person sees the test as "Ended by its
rule" beside "Running in config.ts". Set the status it names in `config.ts` and publish, so code says what visitors
get.

## Redirects and where pages are served

- A redirect between the project's own pages, after a rename say, is code: add `{ from: "/lp/old", to: "/lp/new" }`
  to `doku/redirects.ts` in the same commit. Removing a page with nothing redirecting from it is refused with the
  line to add.
- A redirect that starts anywhere else (an old domain, an old site's address, a whole path ending in `/*`) is a
  setting: `stack.redirects_update`. Given one between our own pages, it refuses with the line for `doku/redirects.ts`.
- `stack.redirects_list` shows both kinds together, each marked code or setting.
- Moving a page group is `stack.placements_set`; the old address keeps redirecting unless the person says otherwise.
- In Production, redirects from a host and placement changes follow the project's "Agents can change where the site
  is served", off by default. Where it's off, your change is recorded as a proposal (the tool answers "Proposed, not
  applied"), so give a `why`: tell the person, who applies or dismisses it in one click under "Where the site is
  served" in Waiting for you. `stack.placements_list` says which way it goes for you. In your sandbox they apply at once.
- An old domain's redirects answer only once that domain is attached to the project, so ask the person to attach
  it in Settings first.

## Rules

- The person decides what goes live. Show them the sandbox first, and never promote around the gate.
- Write the page from the marketing document and what the person told you. Don't invent prices, reviews, numbers or
  logos.
- Links to the site's own pages use `Link` with the page's code path, never `<a href="/...">`.
- Interactive parts go in a file that starts with `"use client"`. Everything else renders on the server.
- Save a decision with `documents_set` and `kind: "decision"` when you choose something the next agent should
  know, such as why a page lives where it does.
- Every refusal has a `fix`. Do what it says.
