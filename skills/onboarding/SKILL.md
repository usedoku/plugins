---
name: onboarding
description: Set up a Doku project. Use when a project isn't set up yet, when Doku says setup is unfinished, or when a person asks to get started with Doku.
---

# Set up a Doku project

Doku is the growth machine for SEO, AEO and PPC. You run it, with the tools on the Doku MCP server.
Setup teaches Doku what the product is, so every later job starts from the same facts.

The person may be watching their progress in the Doku dashboard. Every save shows up there, so save
as you go. Don't wait until the end. The dashboard shows what you build and what's live; people
review and approve there (Waiting for you), and you make the changes.

## Connect first

If you don't have the Doku tools yet, add Doku's MCP server, or ask the person to. They sign in once,
in their browser, and pick the workspace. Someone new to Doku names their workspace first, then approves
you; the project is yours to create next.

If your client can't open that sign-in, sign in with a device code: the `device_authorization_endpoint`
in the OAuth metadata of Doku's authorization server, with the client ID `doku-agent`, the scopes `openid
profile email offline_access`, the MCP server's address as the resource, and `agent` set to your client's
short name (such as `claude-code`, `codex` or `cursor`). Then give the person the link it returns. With `agent`, the page
where they approve you shows your name and logo; without it, only "the Doku agent".

## The rules

- Call `projects_list` first. It says each project's status and its next step.
- Every response says what to do next, or when to stop for a person. Follow it. Don't guess.
- Read the repository and the website first, and ask the person only for what you can't find.
- Tools other than these refuse until setup is finished, with `setup_unfinished`.

## The steps

### 1. Find or create the project

Call `projects_list`. If the project is there, use it. Match the repository's domain, and if you
can't tell which project this is, ask.

If there's no project, call `projects_create` with the domain from the repository, or ask the person
for it. Creating one seeds its marketing document.

### 2. Fill in the marketing document

Call `documents_get` with the project's slug. Then write what you found into the document's
headings and call `documents_set` with `kind: "marketing"` and the `revision` you read. Keep the
headings as they are.

| Heading             | What goes there                                           |
| ------------------- | --------------------------------------------------------- |
| `Product`           | What it is and what it does, in plain words. Required     |
| `Audience`          | Who buys it and what they're trying to get done. Required |
| `Positioning`       | Why someone picks this over the alternatives              |
| `Voice`             | How the brand sounds, with an example or two              |
| `Objections`        | What stops people from buying, and the honest answer      |
| `Customer language` | Words customers use, quoted exactly where you can         |

Write from the site's own copy and docs. Don't invent claims. If a section has nothing
behind it, leave it empty and say so; only `Product` and `Audience` must have content.

### 3. Set the market

Call `projects_update` with `market`, a language and a country such as `en-US`, and the `revision` from
`projects_list`. It's the home market Doku researches. The pages' languages are `locales` in `doku.config.ts`.

Then check how the project measures: `tracking_get`'s `measuring` says its currency (USD by default) and time
zone (UTC by default). If the market's currency differs (`tr-TR` sells in TRY, `de-DE` in EUR) or the person's zone
does, propose them, and on their yes write `currency` and `timeZone` into `doku.config.ts` in the sandbox, as
literals. The person's zone is in the prompt Analytics' settings drawer gives them, or ask.

### 4. Save the competitors

Call `competitors_set` with each competitor's name and domains, and aliases, products and notes
where you have them. Notes hold what you know: why this product wins, pricing, weak spots.

If there really are none, call `competitors_set` with an empty list. That counts as an answer.

### 5. Propose a starter list of prompts

Once brand, market and competitors are saved, draft the questions people ask AI assistants when they look for what
the product does. Read `prompts_track` with nothing first, try a few drafts with `prompts.check`, then propose the list
to the person with a line on why each. Track nothing until they approve it; then add what they approved. If there are
no slots, say what tracking would show and go on. This step never blocks setup.

### 6. Finish setup, or test on a sandbox

Once the details are in, the project is Setting up: pages, collections and forms work on the sandbox, and promoting to
Production waits for the domain and the data sources. Call `stack_check`: it's the setup view, with the status, what
it means, and every layer's state, ways and next step. Follow it rather than this skill where they differ.

- Tell the person in a line each what the domain and the data sources give, and ask whether to set them up now.
  If they'd rather try Doku first, call `projects_update` with `sandbox: true` on their word, never on your own.
- Set up what they agree to, one layer's `next` at a time. The domain needs its host connected, the Cloudflare
  zone or Vercel project that serves it; on Vercel you then add Doku's middleware and deploy, as the domain's next
  step says. For the rest of the stack, read the `stack` skill.
- Steps with `who: "person"` (signing in, approving, their registrar) are theirs: give them the link. You can't
  connect an account yourself. When a connected account offers `choices`, ask which, then `connectors_set`.
- Record their setup choices with `projects_update`, on their word: `paymentsNotApplicable` (their reason) when the
  business takes no payments online, `noAds` when it runs no ads, and `domainLater` or `sourcesLater` when they leave
  one for later (it stays on their project's Home).

None of it blocks other work: offer a landing page, a set of pages, a form or tracking, each with its own skill
(`skills_list`), or `playbooks_search` for other growth work.

## Decisions worth keeping

When you make a decision the next agent should know about, save it with `documents_set` and
`kind: "decision"`, with a title and the reason. Say why, not only what.

## If something refuses

Every refusal has a `fix`. Do what it says. If you lack permission, tell the person who can act:
an owner or editor can finish setup, and members can only read.
