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

### Cline

In Cline, open **MCP Servers** > **Remote Servers** and add `https://mcp.vitalsentinel.com/mcp`, or put this in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "vitalsentinel": {
      "type": "streamableHttp",
      "url": "https://mcp.vitalsentinel.com/mcp"
    }
  }
}
```

Keep `type`: without it Cline falls back to legacy SSE. Cline then asks you to sign in to VitalSentinel.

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

## Tools

Most read tools take an `operation`, and `get_operation_help` documents each one.

| Tool | What it does |
|---|---|
| `list_workspaces` | Workspaces you can access, with plan and number of domains. |
| `list_domains` | Monitored domains. Turns a hostname into the domain_id other tools need. |
| `manage_crux_urls` | Add or remove URLs tracked for CrUX field data. |
| `manage_synthetic_url` | Add, remove or reconfigure Lighthouse test URLs. |
| `run_analytics_report` | Start a web analytics report (25 credits). |
| `manage_goal` | Create, update or delete a conversion goal. |
| `manage_analytics_config` | Change the currency, and whether titles, searches and authors are stored. |
| `manage_funnel` | Create, update or delete a funnel of 2 to 5 steps. |
| `run_search_report` | Start a Search Console report (25 credits). |
| `move_search_queries` | Put Google search queries into a topic, or take them out. |
| `manage_search_dismissal` | Mark a Search Console report row "Not a problem", or undo it. |
| `manage_brand_pattern` | Add, edit, switch or delete a brand term. |
| `manage_priority_urls` | Add or remove URLs that Google index checks inspect first. |
| `manage_robots_annotation` | Add, edit or remove a note on a robots.txt change. |
| `recompute_sitemap_conflicts` | Check stored sitemap URLs against robots.txt again. |
| `manage_alert_rule` | Create, update or delete an alert rule on a metric from list_alert_metrics. |
| `mark_notification_read` | Mark one notification read or unread. get_operation_help explains each action. |
| `delete_notification` | Permanently delete one notification. Cannot be undone. |
| `manage_notification_settings` | Change your notification switches, or which domains are in your summary emails. |
| `manage_report_template` | Create, update, duplicate or delete a report template. |
| `generate_report` | Start a PDF report from a template (25 credits). |
| `manage_watchlist` | Add, change, resume or remove watched pages and their elements. |
| `manage_crawl_issue` | Mark an issue as seen, snooze it, accept it as normal or reopen it. |
| `run_page_check` | Check watched pages now. Costs 25 credits per page, plus up to 5 for status polls. |
| `manage_site_health_config` | Change Site Health settings, pinned pages and ignore rules. |
| `manage_page_monitoring_config` | Change watched elements, ignore rules and other Page Monitoring settings. |
| `check_site_health_again` | Check an issue's pages again after a fix, or retry a blocked crawl. |
| `manage_forms` | Track, change or delete forms, set alerts, or replace the webhook URL (the old one stops). |
| `read_overview` | Start here for a general question about a site: one summary across all modules for a domain, for its crawl, or for a single URL. |
| `read_domain_setup` | How a domain is set up in VitalSentinel: ownership verification, plan limits, which modules deliver data, tracking snippet settings, timeline annotations, API credits and our own crawler. |
| `read_uptime` | Uptime monitoring: is the site up, availability, incidents and downtime, and the checker configuration. |
| `read_response_times` | Server response times measured by the uptime checks: trend, slow checks, per-phase timing. |
| `read_certificates` | SSL/TLS certificates and domain registration: status, expiry dates and history. |
| `read_crux` | Core Web Vitals from the Chrome UX Report (Google field data, LCP, INP, CLS): current values, trends, distributions, period comparison and tracked pages. |
| `read_synthetic_tests` | Lab performance tests (Lighthouse): scores, results, trends, opportunities and test setup. |
| `read_rum` | Real User Monitoring: Core Web Vitals measured on the site's own visitors, by page, device, country and engagement. |
| `diagnose_rum` | Why real visitors get slow or broken pages: LCP, INP, CLS and TTFB breakdowns, rage clicks and JavaScript errors. |
| `read_web_analytics` | Web analytics: visitors, page views, traffic sources, audience, top pages, authors, custom events and live activity. |
| `read_conversions` | Conversions: goals, funnels, forms, e-commerce revenue and products, and why they moved. |
| `read_search_performance` | Google Search Console performance for web search, Discover, News, images, video and Google AI data (ai_search, ai_discover: no queries or position): clicks, impressions, CTR, position by query, page, topic, country, device. |
| `read_indexing` | Google indexing: which URLs are indexed, why the others are not, what changed, and the URL inspection plan. |
| `read_robots_txt` | robots.txt: the current file, which crawlers it blocks, URL tests, draft simulation and AI bot rules. |
| `read_robots_txt_history` | robots.txt over time: versions, changes and their impact, validation, reliability and notes. |
| `read_sitemaps` | XML sitemaps: status, files, URLs, changes, checks, and URLs that conflict with robots.txt. |
| `read_site_health` | Site Health crawl: the score, technical SEO issues found on pages, their evidence and affected pages, and crawl settings. |
| `read_page_changes` | Page monitoring: what changed on watched pages, stored page versions and change trends. |
| `read_alerts` | Alerts and notifications: rules, fired alerts, deliveries, destinations and preferences. |
| `read_reports` | Generated client reports: templates, sections, job status and report data. |
| `read_server_logs` | Server logs: search engine and AI crawler requests by bot, category, page and status code, plus spoofed bots, bots against human traffic, and log source setup. |
| `read_crawled_pages` | Server logs by page: what bots crawl, how often, site sections, and one page in detail. |
| `read_crawl_budget` | Crawl budget from server logs: wasted crawling, duplicate URLs, errors to fix, URLs bots gave up on, crawl drops, and what outages and certificate changes did to crawling. |
| `read_ai_crawlers` | AI crawlers and assistants (GPTBot, ClaudeBot, PerplexityBot and others) in server logs: activity, what each AI company takes and sends back, and whether they obey robots.txt. |
| `compare_crawl_and_search` | Server logs joined with Google Search Console and web analytics: does crawling turn into clicks and visits. |
| `compare_crawl_and_site_files` | Server logs joined with sitemaps and robots.txt: uncrawled and orphan URLs, and whether bots follow the rules. |
| `get_operation_help` | The full contract of one tool or operation: what it answers, units, time window, limits, what it does not cover, every parameter and every result field. |

## Links

- [Documentation](https://docs.vitalsentinel.com/mcp/introduction)
- [Security and privacy of the MCP server](https://docs.vitalsentinel.com/mcp/security)
- [Privacy policy](https://www.vitalsentinel.com/privacy-policy)
- [Terms and conditions](https://www.vitalsentinel.com/terms-and-conditions)
- [Support](https://www.vitalsentinel.com/contact) or support@vitalsentinel.com

## License

The files in this repository are [MIT licensed](LICENSE). The license does not cover the VitalSentinel service or server, or the VitalSentinel name and logo.
