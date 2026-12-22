# VitalSentinel for AI assistants

Ask your AI assistant what broke on your site. [VitalSentinel](https://www.vitalsentinel.com) is SEO and website monitoring for Google and AI search, and this plugin connects your assistant to your live monitoring data through the VitalSentinel MCP server:

- Indexing status, Google Search Console clicks and queries, sitemaps and robots.txt changes
- Page changes, Site Health crawl issues, Core Web Vitals and Lighthouse runs
- Server logs with Googlebot and AI crawler hits, Web Analytics, form and uptime monitoring

The server is remote, at `https://mcp.vitalsentinel.com/mcp` (streamable HTTP, OAuth). The plugin holds configuration and four skills. It runs no code on your machine and contains no API key.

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
| weekly-performance-review | Vitals, uptime and traffic against the preceding period |
| investigate-traffic-drop | Matches a traffic drop against indexing, robots.txt, search and uptime |
| core-web-vitals-triage | Worst pages by LCP and INP, with where the time goes |
| incident-postmortem | One timeline of an outage from all monitors |

## Links

- [Documentation](https://docs.vitalsentinel.com/mcp/introduction)
- [Security and privacy of the MCP server](https://docs.vitalsentinel.com/mcp/security)
- [Privacy policy](https://www.vitalsentinel.com/privacy-policy)
- [Terms and conditions](https://www.vitalsentinel.com/terms-and-conditions)
- [Support](https://www.vitalsentinel.com/contact) or support@vitalsentinel.com

## License

The files in this repository are [MIT licensed](LICENSE). The license does not cover the VitalSentinel service or server, or the VitalSentinel name and logo.
