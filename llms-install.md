# Installing the GreatPages MCP server

GreatPages is a hosted remote MCP server. There is nothing to install or build, and no API key.

Add this entry to the MCP settings:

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

On first use the client starts the OAuth sign-in: a browser window opens, the user signs in to their GreatPages account and approves the permissions. After that, ask "List my GreatPages pages" to confirm it works (it calls `pages_list`).

The user needs a GreatPages account (free sign-up at https://greatpages.com.br).
