# InvisibleBraces Remote MCP Server (v1.0.2)

- **Endpoint:** `https://invisiblebraces.co/api/mcp` (Streamable HTTP, stateless, zero auth, read-only)
- **Official MCP Registry ID:** `co.invisiblebraces/aligner-prices` (v1.0.2)
- **Server Card:** https://invisiblebraces.co/.well-known/mcp/server-card.json
- **Agent Card (A2A):** https://invisiblebraces.co/.well-known/agent-card.json
- **Documentation:** https://invisiblebraces.co/assistants
- **Complete Markdown Reference (`/llms-full.txt`):** https://invisiblebraces.co/llms-full.txt
- **RSS 2.0 Feed:** https://invisiblebraces.co/feed.xml

## 7 Read-Only Tools

1. `list_aligner_brands_in_country` - Active clear aligner brands and published prices across US, UK, AU, CA, NZ, DE, IE, and 20+ markets.
2. `get_aligner_brand` - Supervision model, duration, pricing, retainers, refinements, refund terms, and FDA MAUDE safety record for one brand.
3. `compare_aligner_brands` - Side-by-side comparison of 2 to 4 clear aligner brands.
4. `get_city_invisalign_prices` - Clinic-published Invisalign and clear aligner fee schedules across 45+ cities.
5. `compare_invisalign_prices_by_country` - Cross-country Invisalign fee comparison with ECB USD equivalents.
6. `estimate_aligner_cost` - Interactive 2-year out-of-pocket estimator factoring crowding severity, dental insurance, retainers, and 2027 US FSA ($3,500 limit) / HSA ($4,500 self-only, $9,000 family) tax savings.
7. `calculate_aligner_monthly_payment` - Monthly payment and APR financing calculator (0% to 18% APR) across daytime and nighttime aligners.

## Connect in Claude Desktop, Cursor, Windsurf, or MCP Clients

```json
{
  "mcpServers": {
    "invisiblebraces": {
      "type": "http",
      "url": "https://invisiblebraces.co/api/mcp"
    }
  }
}
```
