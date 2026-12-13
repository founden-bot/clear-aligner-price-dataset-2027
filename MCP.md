# InvisibleBraces Remote MCP Server (`co.invisiblebraces/aligner-prices`)

Query the live 2026-2027 InvisibleBraces clear aligner, Invisalign clinic fee, custom retainer, and US FSA/HSA dataset directly from any MCP-compatible AI client (Claude Desktop, Cursor, Windsurf, ChatGPT Connectors).

- **Remote Streamable HTTP Endpoint:** `https://invisiblebraces.co/api/mcp`
- **Discovery Metadata:** [https://invisiblebraces.co/.well-known/mcp.json](https://invisiblebraces.co/.well-known/mcp.json)
- **Authentication:** None required (free, public, read-only)
- **Directory Submission:** [chatmcp/mcpso#9681](https://github.com/chatmcp/mcpso/issues/9681)

## Client Configuration

```json
{
  "mcpServers": {
    "invisiblebraces": {
      "url": "https://invisiblebraces.co/api/mcp"
    }
  }
}
```

## Live Tools (7)

1. `get_city_invisalign_prices` - Published clinic Invisalign prices in a city (64+ cities across US, UK, AU, CA, AE, IE, ZA, PH, PK).
2. `estimate_aligner_cost` - Real 2-year and monthly out-of-pocket cost comparison of in-office Invisalign vs direct aligners with insurance and HSA/FSA.
3. `calculate_aligner_monthly_payment` - Monthly clear aligner payments, financing interest, and after-tax US FSA/HSA savings.
4. `list_aligner_brands_in_country` - Active clear aligner brands taking new patients in one country with local-currency prices.
5. `get_aligner_brand` - Structured facts on a single clear aligner brand (pricing, status, supervision model, FDA records).
6. `compare_aligner_brands` - Side-by-side comparison of 2 to 4 clear aligner brands.
7. `compare_invisalign_prices_by_country` - Country-by-country Invisalign and clinic-fitted clear aligner price benchmark.

## Key Web Reference Pages

- Global Aligner Prices: https://invisiblebraces.co/prices
- Active Verified Aligner Deals (US): https://invisiblebraces.co/clear-aligner-deals
- Active Verified Aligner Deals (UK): https://invisiblebraces.co/clear-aligner-deals/uk
- Dec 31 US FSA/HSA Aligner & Retainer Guide: https://invisiblebraces.co/clear-aligners-fsa-hsa
- 14 Custom Retainer & Night-Guard Labs: https://invisiblebraces.co/retainers
- Methodology & Open Data Notes: https://invisiblebraces.co/methodology
- AI Assistant & MCP Documentation: https://invisiblebraces.co/assistants
- Machine-Readable Summary: https://invisiblebraces.co/llms.txt
