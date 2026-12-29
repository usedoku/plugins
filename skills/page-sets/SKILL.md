---
name: page-sets
description: Builds a programmatic page set with Doku, one page per item of a collection, with category pages and search, and moves its items from the sandbox to Production. Use when a person wants many pages of the same shape, such as products, locations, integrations, comparisons or guides, or wants a collection's items, their template or their search added, changed, published or taken down. Not for a single one-off page (site) or forms (forms).
---

# Page sets

A page set is a collection and the pages that read it. Its code and its items travel separately:

- **The collection's schema is code**: its fields, which fields pages group and sort by, and its transform and
  computed code. So are the pages that read it: an item page in a slug folder, listings, category pages and
  search. They change the way the `site` skill says, with a commit, a publish and a promote.
- **Items are data, per environment.** In your sandbox every item write is live at once. In Production a write is a
  draft, and drafts reach their pages only through the items' own publish. A promote never brings items across:
  copying does.

## How the work goes

1. **Agree the set with the person**: what one page is about, the fields it needs, how pages group, and where the
   set lives. Where it lives is a placement, which is the person's (the `site` skill).
2. **Declare the collection and its item page first** in your sandbox, from the framework's docs on collections,
   one small write at a time. The schema reaches your sandbox at every clean save, with no build, so you can write
   items at once (`items_set`). The transform and computed code runs in your sandbox's dev server, so keep the
   sandbox open while you write items.
3. **Write a few items, then look.** Open one item's page with `links_create` (kind preview), show the person with
   `links_create` (kind dashboard), and write the rest in batches only once those read well. An item's own image is
   one the project has (`media.list`) or an upload (`uploads_create`, kind media); an image every page shares, such
   as a logo, is a file in the code.
4. **Code to Production first.** Production takes items only for a collection its live build declares, so the code
   is published and promoted before any item goes across (the `site` skill).
5. **Then the items.** `collections.items_copy` from your sandbox to Production brings them as drafts, keeping their
   ids, so copying again updates the same items. Then they are published: `items_publish`, or by the person from
   Waiting for you.
6. **Check** what visitors get with `collections_search`, and what is still a draft with `items_list`.

**Changing a live set.** To start from real content, copy Production's items to your sandbox, change them there,
and copy them back. A changed field in the code changes every page at the next build; renaming a field is declared
in the code, so stored values follow it, not done by writing every item again.

## Who decides

- **Making items live is the person's**, as a promote is. Call `items_publish` only when they ask you to and
  your permissions let you put changes live. Otherwise the collection waits under Content in Waiting for you, where they publish
  it in one click: tell them, with the link the answer gives.
- **Other people's drafts.** Production's drafts are shared: the publish answer marks changes that aren't yours.
  Tell the person about those before they publish.
- **Removed fields.** A field taken out of the code keeps its stored values until `forms.fields_data_delete` drops
  them for good. That can't be undone: ask first.

## What things mean

- **Item pages aren't on a build's review address.** They are made from Production's items once the build is live,
  so show the person item pages from your sandbox.
- **The same item call does different things by environment**: live at once in your sandbox, a draft in
  Production. Name the environment you mean.

## Rules

- Pages of one shape are a collection from the second page on, even for five: page folders copied from one
  template can't be listed, searched, edited as data or copied as items, and turning them into a collection later
  means rewriting them.
- Look at real pages before writing hundreds: a template or schema fix costs little on five items and a lot on five
  hundred.
- Write from the guides for this collection (`guides_get` with work and collection), the person and sources you can name. Don't invent facts, prices or reviews:
  every page is a public claim. A field with no source stays empty.
- In a page's text, use a table to compare, a diagram for steps or a decision, a chart for numbers over time, and an
  image to show something real. None is decoration: a page that needs none has none.
- Code before items in Production, and items' publish behind the person's yes.
