# VitalSentinel for AI assistants

Ask your AI assistant what broke on your site. [VitalSentinel](https://www.vitalsentinel.com) is SEO and website monitoring for Google and AI search, and this plugin connects your assistant to your live monitoring data through the VitalSentinel MCP server:

- Indexing status, Google Search Console clicks and queries, sitemaps and robots.txt changes
- Page changes, Site Health crawl issues, Core Web Vitals and Lighthouse runs
- Server logs with Googlebot and AI crawler hits, Web Analytics, form and uptime monitoring

The server is remote, at `https://mcp.vitalsentinel.com/mcp` (streamable HTTP, OAuth). The plugin holds configuration and skills. It runs no code on your machine and contains no API key.

## Before you start

You need a VitalSentinel account with at least one monitored domain. Tool calls use the API credits of your workspace.

When you connect, a browser opens: sign in, choose which workspaces to share and review the permissions. A browser sign-in is **not read-only**. The assistant can also change and delete monitoring settings such as alert rules, permanently delete notifications, and start checks that use credits, within what your workspace role allows. You can revoke the connection at any time under Connected apps in your account settings.

## Install

### Claude

On claude.ai or Claude Desktop, go to **Customize** > **Connectors** > **Add custom connector** and enter `https://mcp.vitalsentinel.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http vitalsentinel https://mcp.vitalsentinel.com/mcp
```

Then run `/mcp` and sign in. To get the skills too, load a clone of this repository with `claude --plugin-dir <folder>`.

### Cursor

Add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "vitalsentinel": {
      "url": "https://mcp.vitalsentinel.com/mcp"
    }
  }
}
```

### Grok Build

Start Grok Build with a clone of this repository as a plugin: `grok --plugin-dir <folder>`.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=vitalsentinel&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.vitalsentinel.com%2Fmcp%22%7D)

### Gemini CLI

```bash
gemini extensions install https://github.com/VitalSentinel/mcp-plugin
```

### Other clients

Any client that supports remote MCP servers with OAuth can use `https://mcp.vitalsentinel.com/mcp`. [Connect a client](https://docs.vitalsentinel.com/mcp/connecting) covers more clients and API keys.

## Example questions

- Which pages dropped out of Google this week, and what changed on them?
- Which AI crawlers fetched my product pages this week, and were any blocked?
- Which pages regressed on LCP this month?
- Give me a postmortem for last night's outage.

## Skills

| Skill | What it does |
|---|---|
| weekly-performance-review | Core Web Vitals, uptime and traffic against the preceding period |
| investigate-traffic-drop | Matches a traffic drop against indexing, robots.txt, search and uptime |
| core-web-vitals-triage | Worst pages by LCP, INP and CLS, with where the time goes |
| incident-postmortem | One timeline of an outage from uptime checks, synthetic tests, JavaScript errors and alerts |
| ai-crawler-review | Which AI crawlers fetched your pages, and which were blocked |
| indexing-drop-check | Pages that dropped out of Google, and what changed on them |
| googlebot-crawl-errors | Googlebot errors by site section, from your server logs |
| release-check | What changed on your key pages since the last release |
| page-change-audit | Noindex, canonical and title changes on watched pages |
| robots-txt-review | What robots.txt changes block, for Google and AI crawlers |
| search-console-opportunities | Google Search Console queries and pages worth improving |
| site-health-triage | Which crawl issues to fix first, and whether fixes worked |
| sitemap-health-check | Failing sitemap files and broken or unindexed sitemap URLs |
| crawl-budget-review | Where Googlebot wastes crawling |
| monthly-client-report | Last month's traffic, search, conversions, Core Web Vitals and uptime |
| new-domain-onboarding-check | What a new domain still needs before it is fully monitored |
| lighthouse-regression-check | Which Lighthouse results got worse, when and why |
| alert-rule-setup | Alert rules for the problems you want to hear about |
| ssl-expiry-check | Certificates and domain names about to expire |
| uptime-sla-report | Availability, downtime and outages against an SLA target |
| form-conversion-drop | Why a form gets fewer submissions |
| conversion-funnel-review | Where conversions come from and where visitors drop off |
| javascript-error-triage | Which JavaScript errors affect the most visits |
| crux-vs-rum-comparison | Google's CrUX field data next to your own measurements |
| site-migration-check | Redirects, indexing, robots.txt and sitemaps around a move |

## Links

- [Documentation](https://docs.vitalsentinel.com/mcp/introduction)
- [Security and privacy of the MCP server](https://docs.vitalsentinel.com/mcp/security)
- [Privacy policy](https://www.vitalsentinel.com/privacy-policy)
- [Terms and conditions](https://www.vitalsentinel.com/terms-and-conditions)
- [Support](https://www.vitalsentinel.com/contact) or support@vitalsentinel.com

## License

The files in this repository are [MIT licensed](LICENSE). The license does not cover the VitalSentinel service or server, or the VitalSentinel name and logo.
