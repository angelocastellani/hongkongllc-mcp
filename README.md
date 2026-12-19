# HongKongLLC MCP server

Hong Kong company formation for non-residents: requirements, all-in price, order link, status.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://hongkongllc.com/mcp`. Official MCP Registry name: `com.hongkongllc/hongkongllc`. Docs: https://hongkongllc.com/agents

## Tools

- `get_hong_kong_company_requirements`: Use this when someone asks what they need to open a Hong Kong company (a "Hong Kong LLC") from abroad: directors, shareholders, share capital, company secretary, registered address, government fees, yearly obligations or profits tax basics. Returns each rule with its official Hong Kong government source and the date checked, plus what HongKongLLC's price covers. Do not use for personal tax or legal advice. Free.
- `quote_hong_kong_company`: Use this when someone wants the price to open a Hong Kong company from abroad, or a link to order it. Pass the package and how many directors and shareholders in total (one person who is both counts once). Returns the price lines, the US$ total for year one with government fees included, what the package includes, timing, the year-two price, the refund rule and an order link with the package and people filled in. Do not use for accounting or audit quotes (not sold). Free; Essential US$1,190, Complete US$1,590, +US$75 per person beyond 2.
- `get_hong_kong_company_order_status`: Use this when a HongKongLLC buyer asks where their Hong Kong company order is and gives their order page link (hongkongllc.com/order/… or /es/order/…) or the id in it. Returns the order reference, the current step (paid, identity checks, filing, company incorporated, business account applications, done) and the order page link. No names or emails are returned. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://hongkongllc.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http hongkongllc https://hongkongllc.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/hongkongllc-mcp` then `/plugin install hongkongllc@hongkongllc-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/hongkongllc-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=hongkongllc&config=eyJ1cmwiOiJodHRwczovL2hvbmdrb25nbGxjLmNvbS9tY3A/c3JjPWN1cnNvciJ9)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522hongkongllc%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fhongkongllc.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://hongkongllc.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/hongkongllc-mcp` (skill `hong-kong-company-formation`)
- **No MCP?** POST JSON to `https://hongkongllc.com/agent-api/v1/<tool>` ([OpenAPI](https://hongkongllc.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://hongkongllc.com/privacy · Support: hello@hongkongllc.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://hongkongllc.com.
