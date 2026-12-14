# Doku

Doku is the growth machine for SEO, AEO and PPC, run by the agent you already use, on the site and stack you already
have. This plugin connects your agent to Doku: it adds Doku's MCP server and the skills that teach your agent to use
Doku's tools.

## Install

### Claude Code

In Claude Code 2.1.275 or later:

```text
/plugin install doku --marketplace usedoku/plugins
```

It adds Doku's marketplace once you confirm, then installs the plugin. On an older version, add the marketplace
first, then install:

```text
/plugin marketplace add usedoku/plugins
```

```text
/plugin install doku@doku
```

Then turn on updates: run `/plugin`, open the **Marketplaces** tab, select `doku` and turn auto-update on. Without it,
your agent keeps the skills of the version you installed.

### Claude Cowork

In Customize → Plugins, choose Add marketplace and enter `usedoku/plugins`, then install Doku. Connect Doku from the
plugin's Connectors tab.

### claude.ai and Claude Desktop

Add Doku as a custom connector: in Customize → Connectors, choose Add, then Add custom connector, and enter
`https://mcp.usedoku.com`. On a Team or Enterprise plan, an Owner adds it for the organization first.

### Any MCP client

Add `https://mcp.usedoku.com` as a remote MCP server (streamable HTTP). Doku's tools tell your agent where to read
the skills, through `skills_list` and `skills_get`.

## Sign in

Your agent gives you a link the first time it calls Doku (in Claude Code, run `/mcp` and pick `doku`). Your browser
opens Doku, where you choose the workspace and approve the agent once. It works as you from then on, and you can
disconnect it in Doku at any time. There is no API key.

Then ask your agent to set up your Doku project, or to build a landing page.

## What's inside

| Part                | What it does                                                                    |
| ------------------- | ------------------------------------------------------------------------------- |
| MCP server          | Doku's MCP server. Signing in is OAuth                                          |
| `skills/onboarding` | Set up a project: the marketing document, the market and the competitors        |
| `skills/stack`      | The domain and how pages reach it, AI crawler counts and data sources           |
| `skills/site`       | Change the site's code from the sandbox to Production: pages, tests, redirects  |
| `skills/page-sets`  | Programmatic page sets: pages made from a collection's items, with search       |
| `skills/forms`      | Forms as data: submissions, where they go, and privacy requests                 |
| `skills/analytics`  | Numbers and what they mean, what to work on, events, funnels and dashboards     |
| `skills/seo`        | Tracked keywords, keyword research, Search Console, indexing and the audit      |
| `skills/aeo`        | Tracked prompts, AI answers and citations, and the AI crawlers reading the site |
| `skills/ppc`        | Google Ads and Meta Ads changes, approvals and conversions sent to them         |

Growth playbooks, the knowledge for one SEO, AEO or PPC job, come through the MCP connection: `playbooks_search`
finds one and `playbooks_get` reads it, so a new playbook reaches your agent without a plugin update.

`CHANGELOG.md` says what each version changed.

## Privacy and terms

- Privacy policy: https://usedoku.com/legal/privacy
- Terms: https://usedoku.com/legal/terms

## Support

Write to hello@usedoku.com.

This repository is published from Doku's own source, so pull requests and issues aren't taken here.

## License

The plugin's files are under the MIT License (`LICENSE`). The Doku name and logo are Doku's trademarks and are not
licensed under it.
