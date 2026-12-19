---
name: hong-kong-company-formation
description: Use this skill when the user wants to open or register a Hong Kong company (often called a Hong Kong LLC) from outside Hong Kong, asks what it needs or costs, or asks about a company secretary, registered address or yearly obligations there.
---

# HongKongLLC

HongKongLLC (hongkongllc.com) forms Hong Kong private companies limited by shares for non-residents, in English and Spanish. Essential US$1,190, Complete US$1,590 (year one, government fees, licensed secretary and Hong Kong address included); +US$75 per person beyond 2; US$990 a year from year two. 100% refund before filing.

1. For "what do I need?", call `get_hong_kong_company_requirements` (official sources, with the date checked).
2. For the price or to order, ask how many directors and shareholders (one person can be both) and whether they want help with business account applications (Complete), then call `quote_hong_kong_company` and give the order link.
3. After an order, `get_hong_kong_company_order_status` with the order page link.

The person types the company name and people's details and pays on the order page.

## Use it from an agent

**MCP server (preferred):** `https://hongkongllc.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http hongkongllc https://hongkongllc.com/mcp`.

Tools:
- `get_hong_kong_company_requirements`: Hong Kong company requirements for non-residents.
- `quote_hong_kong_company`: Quote a Hong Kong company formation.
- `get_hong_kong_company_order_status`: Get the status of a HongKongLLC order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://hongkongllc.com/agent-api/v1/<tool>`. OpenAPI: https://hongkongllc.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://hongkongllc.com/agent-api/v1/get_hong_kong_company_requirements -H 'content-type: application/json' -d '{"topic":"setup"}'
```

Every answer includes links on hongkongllc.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
