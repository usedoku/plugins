# Changelog

Every version of the Doku plugin, newest first. Claude Code offers an update when the version changes.

## 2.0.1

- The skills point to Doku's tools for commands and addresses instead of spelling them out. What they teach is
  unchanged.

## 2.0.0

Doku's MCP tools were redesigned so the whole listing fits in about 195 KB instead of 535 KB. Old tool names are gone,
so update anything of yours that calls them by name.

- Tools are named `<noun>_<verb>`, such as `files_update`, `builds_publish`, `links_create`, `keywords_search` and
  `connectors_list`. Playbooks are `playbooks_search` and `playbooks_get`.
- Google Ads, Meta Ads, Search Console, GA4, Stripe and Polar operations, and Doku's rarely used ones, are now in a
  catalogue. Find them with `operations_search`, read one with `operations_get`, and call it with `operations_read`
  or `operations_run`, by an id such as `google_ads.query` or `audit.run`.
- Everyday ad work uses the `ads_*` tools, the same on Google Ads and Meta Ads: list accounts, campaigns, ad groups,
  ads and negatives, and set status, budget, bidding and URL tags.
- Every write takes `check: true` to validate and preview without applying, and an `idempotencyKey` (a new key per
  change). It answers `done`, `waiting` (a person approves it in Doku), `refused` or `checked`.
- The six skills name the new tools and ids.

## 1.0.1

- The plugin's listing links to its documentation and to support.

## 1.0.0

- The first public version. Doku's MCP server at `https://mcp.usedoku.com`, signed in with OAuth, and six skills:
  `onboarding`, `stack`, `landing-page`, `page-sets`, `forms` and `tracking`. Growth playbooks come through the MCP
  connection with `playbook_search` and `playbook_get`, so a new playbook reaches you without a plugin update.
