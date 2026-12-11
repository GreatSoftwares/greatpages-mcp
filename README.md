<p align="center">
  <img src="assets/logo.png" alt="GreatPages" width="120" height="120">
</p>

# GreatPages MCP Server

[![AllMCPs](https://allmcps.com/api/badge/greatpages?style=shield)](https://allmcps.com/mcp/greatpages)

Official remote [Model Context Protocol](https://modelcontextprotocol.io) server for [GreatPages](https://greatpages.com.br), the landing page builder.

Connect Claude, ChatGPT, Cursor, VS Code or any MCP client to your GreatPages account and work on your pages by talking to your assistant.

- **Server URL:** `https://mcp.greatpages.com.br/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 with dynamic client registration and PKCE. No API key to copy: on first use your client opens the browser, you sign in to GreatPages and choose which permissions to grant.
- **Official MCP Registry:** `br.com.greatpages/greatpages`
- **Docs:** https://www.greatpages.com.br/mcp-html

You need a GreatPages account. [Sign up for free](https://greatpages.com.br).

## What you can do

- List, create, duplicate, move and edit landing pages
- Import an existing HTML site (ZIP or HTML) as a GreatPages page
- Publish and unpublish pages
- Create and manage A/B tests
- Connect domains and set up redirects
- Read leads captured by your pages
- Read page analytics (visits and conversions), plan usage and team members

Actions that change what is live (publishing, unpublishing, connecting or deleting a domain, starting or finishing an A/B test) always ask for your confirmation first. The server only exposes the tools your granted permissions and your role allow.

## Example prompts

- "List my GreatPages pages and tell me which ones are published."
- "Create a page called Black Friday Offer from a free template."
- "How many visits and conversions did my course page get this week?"
- "Show me the leads captured by my ebook page."
- "Publish my course page."

## Setup

### Claude (claude.ai and desktop)

Settings → Connectors → Add custom connector, and paste `https://mcp.greatpages.com.br/mcp`.

### Claude Code

```bash
claude mcp add --transport http greatpages https://mcp.greatpages.com.br/mcp
```

### Cursor

`~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "greatpages": {
      "url": "https://mcp.greatpages.com.br/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "greatpages": {
      "type": "http",
      "url": "https://mcp.greatpages.com.br/mcp"
    }
  }
}
```

### Cline

`cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "greatpages": {
      "type": "streamableHttp",
      "url": "https://mcp.greatpages.com.br/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/GreatSoftwares/greatpages-mcp
```

### Windsurf, Zed and other clients

Use the same URL. If your client asks for a transport, choose `http` / `streamable-http` (not `sse` or `stdio`).

## Permissions

Read: pages, analytics, leads, domains, account, billing, team.
Write: pages:write, pages:publish, domains:write, projects:write.

## Support

- Website: https://greatpages.com.br
- Help center: https://ajuda.greatsoftwares.com.br/pt-br/
- Email: tecnologia@greatsoftwares.com.br
- Privacy: https://www.greatsoftwares.com.br/aviso-de-privacidade
- Terms: https://www.greatsoftwares.com.br/termos-de-uso

This repository holds the public documentation and registry metadata of the hosted server. The server itself is operated by GreatSoftwares.
