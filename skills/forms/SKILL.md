---
name: forms
description: How Doku's forms work, declared in the site's code, every submission kept as typed data and sent on to destinations, with spam and bot checks built in. Use when a person wants a signup, lead, contact or application form, asks about submissions or where they go, wants a failed delivery sent again, a destination paused, a derived field worked out again, or someone's data deleted. Not for the page around the form (site) or counting conversions (analytics).
---

# Forms

A form is code; what it collects is data.

- **The form is code**: its fields, its derived fields (worked out from the answers, such as a score) and its
  destinations. It changes the way the `site` skill says. A form file isn't a page's config, so every change to it is
  a full build, never the fast path.
- **A destination names a slot** of `doku.config.ts`'s `connections`; the person attaches an account to it in
  Settings › Connectors. The secret stays there, out of the code, which anyone with the repository can read. A derived
  field reads through a slot the same way, reads only.
- **Submissions are data, per environment**, kept as typed rows with every delivery attempt. Everything submitted in
  a sandbox is a test and still reaches the sandbox's destinations, except email: only Production emails people. Spam is kept apart and never delivered.
- **A destination's pause** is a hold set per environment, not a change to the form.
- **A stored submission is also a `form_submit` event**, so a form can be a test's goal or a funnel's step (the
  `analytics` skill).

## How the work goes

**Adding a form.**

1. Ask what the form is for, what each answer is used for, and where submissions should go.
2. If a destination needs a slot no account fills, ask the person to attach one in Settings › Connectors; Promote waits
   for it, and for an email slot until the person has said there who gets the emails. Code in every sandbox and in Production can read any sheet that account opens: ask for one that holds only
   the sheets the site should read.
3. In your sandbox, declare the form from the framework's docs on forms and render it on its page. Then the `site`
   skill's workflow: write reports, the site check, commit.
4. Try it yourself in your sandbox: send one submission as the forms doc shows, read it with `submissions_get`, and
   send a made-up one through each destination with `forms.destinations_test`.
5. Production when the person asks, like any page change.

**Looking after it.**

- **Failed deliveries**: `forms_list` shows waiting work; `submissions_list` on the delivery state finds the failed
  ones and `submissions_get` shows each attempt. Fix the cause, then `forms.submissions_resend`.
- **A misbehaving destination**: `forms.destinations_pause` holds its deliveries, losing none;
  `forms.destinations_resume` sends them in order. Stopping one for good is a code change.
- **A derived field that changed**: `forms.submissions_recompute` as a dry run first, show the person the sample
  before and after, then apply it. A new derived field fills in for older submissions by itself once live.
- **A privacy request**: confirm with the person, then `forms.submissions_delete` with the person's email.

## Who decides

- **In Production** anyone on the project reads. Your permissions decide a write: it runs, waits for a
  person to allow it, or is refused, and the answer says which.
- **Deleting for good** (`forms.submissions_delete`, `forms.fields_data_delete`) waits for the person's yes: there is
  no undo, and it's recorded in the audit log.
- **Applying a recompute** waits until the person has seen the dry run: a derived field may call an outside service
  for every submission.
- **Connections** are the person's to make, in Settings.

## What things mean

- **`forms_list` shows only forms the live code declares.** A form removed from the code still has its submissions
  counted in Analytics (`form_submit:<form>`), so give the count when asked, even then.
- **Delivered stays delivered.** A resend sends only what didn't go out; a delete doesn't reach copies already
  delivered: pass on where the answer says they are, for the person to remove there.
- **Private fields come masked** from every tool. That is the person's privacy setting, not a fault to work around.
- **A pause is not a stop.** Deliveries wait while paused and all go out on resume.

## Rules

- Collect only what will be used, and say on the form what happens with it: every field is personal data the
  person must answer for.
- Keep secrets in Settings connections, never in the form's code, which anyone with the repository can read.
- Delete for good only after the person confirms, and tell them where delivered copies remain.
