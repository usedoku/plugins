---
name: forms
description: Add a form to a Doku page and work with what it collects, as data. Use when a person wants a signup, lead, contact or application form, asks about submissions or where they go, wants a failed delivery sent again, or has a privacy request to delete someone's data.
---

# Forms as data

A form is declared in the site's code and rendered on a page. Every submission is kept as typed data: you read it,
filter it and search it with the tools, and its destinations send it on, such as to a webhook. Spam checks and the
invisible bot check come with every form.

## Before you start

- Call `projects_list`, then `documents_get` for the marketing document. A project that isn't set up refuses with
  `setup_unfinished`: read the `onboarding` skill first.
- Ask what the form is for, what each answer is used for, and where submissions should go. Ask only for what will
  be used.
- Pages are built the way the `landing-page` skill says. Read it if you haven't.

## The tools

| Tool                                                      | What it's for                                                   |
| --------------------------------------------------------- | --------------------------------------------------------------- |
| `forms_list`                                              | The forms the live code declares, their totals and destinations |
| `submissions_list`, `submissions_get`                     | Read submissions, filtered and searched, with their deliveries  |
| `forms.submissions_resend`, `forms.submissions_recompute` | Send failed deliveries again, or work derived fields out again  |
| `forms.destinations_pause`, `forms.destinations_resume`   | Hold a destination's deliveries, and let them go                |
| `forms.destinations_test`                                 | Send a made-up submission through one destination for real      |
| `forms.submissions_delete`, `forms.fields_data_delete`    | Delete for good: submissions, or one removed field's values     |

Without an `environment` they work on your sandbox. In Production anyone on the project can read; an owner's or
editor's agent may recompute, and writes anything else only where the project lets agents promote.

## Adding a form

1. In the sandbox, read `node_modules/@doku/site/docs/forms.md`, which matches the installed framework version.
2. Declare the form in `doku/forms/<name>.ts`, with its fields, any computed or derived fields, and its
   destinations. A destination names a connection a person made in Doku's Settings. If the one it needs isn't
   there, ask the person to make it; never put a secret or a URL with a key in the code.
3. Render it on a page with `Form`, write until the report is `clean`, run `bun x doku check`, commit and publish to
   your sandbox.
4. Send a submission yourself: in your sandbox a plain `curl` POST to the form, with no bot check, is stored as a
   test (`_test: true`); the framework's forms doc shows the request. A `403` for the bot check means the request carried
   a `cf-turnstile-response` or went to Production: in your sandbox send none. Read it with `submissions_get`, and
   try each destination with `forms.destinations_test`.
5. When the person asks, publish to Production: the build waits for them to promote it in Doku, from Waiting for
   you, and you tell them which build. Call `builds_promote` only when they ask you to and the project lets agents
   promote. Follow a build with `builds_get` and `waitMs`, never by
   sleeping between calls. If `builds_publish` times out it has usually started: check `builds_list` before publishing
   again.

## Looking after submissions

- **Deliveries that failed.** `forms_list` shows waiting work. `submissions_list` filtered on `_delivery` finds the
  failed ones and `submissions_get` shows each attempt; once the cause is fixed, `forms.submissions_resend` sends them.
  What was delivered stays delivered.
- **A destination that's misbehaving.** `forms.destinations_pause` holds its deliveries, losing none, and says why.
  `forms.destinations_resume` lets them go in order. That's a hold on deliveries, not a change to the form.
- **Stopping a destination for good** is code: remove it from the form's `destinations`, or narrow it with `when`,
  commit and publish. A form file isn't `config.ts`, so it's a full build, not the fast path.
- **A new derived field** is worked out for older submissions by itself once its build goes live.
- **A derived field that changed.** `forms.submissions_recompute` works it out again for every kept submission, or a range
  of dates. Run it with `dryRun: true` first and show the person the sample before and after, then apply it. Nothing
  is sent again.
- **Spam** is left out of `submissions_list` unless you ask for it.

## Privacy

- Asked what people wrote, or for their names and emails, say the contents stay private and give what's allowed: how
  many submissions came, by day and by form. `analytics_query` with `{ "event": "form_submit:<form>", "count": "times" }`
  and `interval: "day"` counts one form's; `form_submit` alone counts every form's. `analytics_sources_list` lists the forms
  that have submissions. Give the count even when the form isn't declared in the live code any more.
- Private fields come masked from every tool. Don't try to work around it.
- A person asking for their data to be deleted: `forms.submissions_delete` with their `email` deletes every submission
  holding it, for good, and records it in the audit log. Confirm with the person before you call it. Doku doesn't
  delete what it already delivered: pass on where the `copies` it names are.
- When a field is removed from the code, `forms.fields_data_delete` drops its stored values for good. Ask first.

## Rules

- Collect only what's used, and say on the form what happens with it.
- A stored submission is a `form_submit` event, so a form can be a test's goal. The `tracking` skill covers
  goals and funnels.
- Every refusal has a `fix`. Do what it says.
