---
name: page-sets
description: Build a programmatic page set with Doku, one page per item of a collection, with category pages and search. Use when a person wants many pages of the same shape, such as products, locations, integrations, comparisons or guides, or wants to add, change or publish a collection's items.
---

# Build a programmatic page set

A collection is typed content: its schema lives in the site's code, its items live in Doku, and each live item gets
its own page. You declare the collection and its page in the sandbox, write items with the tools, and publish both:
the code through a build, the items through their own gate.

## Before you start

- Call `projects_list`, then `documents_get` for the marketing document. A project that isn't set up refuses with
  `setup_unfinished`: read the `onboarding` skill first.
- Agree the set with the person: what one page is about, which fields it needs, how pages group into categories, and
  where the set lives. Where there's a Search Console or keyword connection, `keywords_search` and `serps_get` say
  which pages are worth making; without one they answer `needs_connection`, and you work from what the person knows.
- Pages are built the way the `landing-page` skill says: sandbox, write reports, `bun x doku check`, commit,
  publish, promote. Read it if you haven't.

## The tools

| Tool                                 | What it's for                                                            |
| ------------------------------------ | ------------------------------------------------------------------------ |
| `collections_list`                   | The collections your code declares, their schemas and items by state     |
| `items_list`, `items_get`            | Read items, filtered and sorted through the collection's own query       |
| `items_set`                          | Create or update up to 200 items a call                                  |
| `collections.items_delete`           | Delete items, or take their pages down and keep them                     |
| `collections.items_copy`, `jobs_get` | Copy items between your sandbox and Production, and follow a long copy   |
| `items_publish`                      | Make Production's drafts live: the gate for items                        |
| `uploads_create` (kind media)        | An upload link for an image or a file, for `d.image` and `d.file` fields |
| `collections_search`                 | Search live items the way visitors will                                  |
| `links_create` (kind dashboard)      | Show the person a collection, an item or an item's page, live            |

## The workflow

### 1. Declare the collection and its pages

In the sandbox, read `node_modules/@doku/site/docs/collections.md`, and `docs/files.md` before an item shows an image
(an item's own image is a `d.image` upload; a logo shared by every page is imported in code): they match the framework version this site has
installed. Then write:

- the collection, in `doku/collections/<name>.ts`, with a slug field, the fields a page needs, `facet: true` on what
  pages group by and `sort: true` on what they're ordered by;
- the item page, in a `[slug]` folder such as `pages/guides/[slug]/page.tsx`;
- an index, category pages and a search query where the set needs them.

An index of them all is a listing: `pages/guides/page.tsx` passing a query with no route slot to `definePage`
(collections.md, "Listings"). Never fake one with a category page on a one-value facet.

Save early, in small steps: the person watches each clean edit in the Doku dashboard within a second, so write the
collection and a first version of the item page straight away, then grow the page and add category pages one
write at a time, not all at once. The collection reaches your sandbox with every clean save, no build needed:
`collections_list` shows it, and you can write items to it straight away. Its `transform` and `computed` code runs in
your dev server, so keep the sandbox open while you write items. Commit as you go; `builds_publish` only when someone
outside the project needs a link (`links_create` (kind share)).

### 2. Write items in your sandbox

Without an `environment`, the item tools work on your sandbox, where every write is live at once. Call `items_set`
with a few items first. Each answers with its state, any problems against the schema and the page that changed:
look at one with `links_create` (kind preview) and check it reads well before writing the rest, in batches of up to 200. Show the
person with `links_create` (kind dashboard): `place: "page"` with the item page's code and an item's slug opens that item's page,
and `place: "collection"` opens the items as a table. It's live, so send it after the first items and after each
change they asked for.

For images, call `uploads_create` (kind media), PUT the bytes to the `url` it gives with the content type, and put the `value` it
gives in the field.

### 3. Publish the code to Production

When the person asks for it, `builds_publish` with `environment: "production"` and a short `title` for them (at most 60
characters, such as "Comparison pages for 8 competitors"). The build waits for them to promote it in Doku, from Waiting
for you: tell them so, with the link `builds_publish` gives. Call `builds_promote` only when they ask you to and the project lets
agents promote. One publish per commit: if a `builds_publish` call times out, it has
usually started, so call `builds_list` and give the build a minute to appear before publishing again (a repeat of
the same commit answers with the build already under way). A newer publish from your branch replaces your build still
waiting in the queue at once, and your staged one once the newer is staged. Items
can't go to Production before the code that declares their collection is live there.

### 4. Bring the items across and publish them

`collections.items_copy` from `sandbox` to `production` copies them as drafts, keeping ids, so copying again updates. A long
copy answers with an operation: follow it with `jobs_get`. In Production, `items_set` and `collections.items_delete` also
land as drafts.

Drafts reach their pages only through `items_publish`. You may call it only where the project lets agents promote;
otherwise the collection waits under "Content" in Waiting for you in the Doku dashboard, where a person publishes
it in one click (with Undo): tell them, with the link the answer gives. The answer lists every change, marking
those that aren't yours: tell the person about those.

### 5. Check

`collections_search` with the words a visitor would type shows what search returns. `items_list` with a state shows
what's still a draft.

## Changing a live set

- To start from real content, `collections.items_copy` from `production` to `sandbox`, change it there, and copy it back.
- A changed field in the code changes every page at the next build. Rename a field with `renamedFrom` in the code,
  not by writing items again.
- `collections.items_delete` keeps deleted items 30 days, so Undo works. With `unpublish`, the page comes down and the item
  stays.
- `collections_list` in Production shows any display a person chose in the dashboard: fold it into the code when
  you next edit it.
- When a field is removed from the code, its values stay until `forms.fields_data_delete` drops them for good. Ask first.

## Rules

- Every page must be worth reading on its own. Don't make pages that differ only by a swapped word.
- Write from the marketing document, the person and sources you can name. Don't invent facts, prices or reviews.
- Write in your sandbox first, and look at real pages before writing hundreds.
- Every refusal has a `fix`. Do what it says.
