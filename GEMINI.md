# GreatPages

The `greatpages` MCP server connects you to the user's GreatPages account (landing page builder).

- The first tool call opens the GreatPages login in the browser (OAuth). The user approves the permissions there.
- Before creating a page, list the user's projects and ask which project the page belongs to.
- To create a page, write complete HTML and import it with the page import tool, then publish it. Read the import report before publishing.
- Forms in the HTML become leads in GreatPages; conversion buttons are counted as conversions.
- Publishing and unpublishing ask the user for confirmation. Never publish without the user asking.
- Custom domains: create the domain, guide the user through the DNS records, refresh SSL, then republish the page on that domain.

Docs: https://www.greatpages.com.br/mcp-html
