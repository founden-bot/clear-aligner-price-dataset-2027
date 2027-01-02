# InvisibleBraces Remote MCP Server (v1.3.0)

- **Endpoint:** `https://invisiblebraces.co/api/mcp` (Streamable HTTP, stateless, zero auth, read-only)
- **Official MCP Registry ID:** `co.invisiblebraces/aligner-prices`
- **Server Card:** https://invisiblebraces.co/.well-known/mcp/server-card.json
- **Agent Card (A2A):** https://invisiblebraces.co/.well-known/agent-card.json
- **AI Catalog:** https://invisiblebraces.co/.well-known/ai-catalog.json
- **OpenAPI 3.1 Spec:** https://invisiblebraces.co/openapi.json
- **AGENTS.md:** https://invisiblebraces.co/AGENTS.md
- **Documentation:** https://invisiblebraces.co/assistants
- **Complete Markdown Reference (`/llms-full.txt`):** https://invisiblebraces.co/llms-full.txt
- **RSS 2.0 Feed:** https://invisiblebraces.co/feed.xml

## 12 Read-Only Tools

1. `list_aligner_brands_in_country` - Active clear aligner brands and published prices across US, UK, AU, CA, NZ, DE, IE, and 20+ markets.
2. `get_aligner_brand` - Supervision model, duration, pricing, retainers, refinements, refund terms, and FDA MAUDE safety record for one brand.
3. `compare_aligner_brands` - Side-by-side comparison of 2 to 4 clear aligner brands.
4. `get_city_invisalign_prices` - Clinic-published Invisalign and clear aligner fee schedules across 80+ cities.
5. `compare_invisalign_prices_by_country` - Cross-country Invisalign fee comparison with ECB USD equivalents.
6. `estimate_aligner_cost` - Interactive 2-year out-of-pocket estimator factoring crowding severity, dental insurance, retainers, and 2027 US FSA ($3,500 limit) / HSA ($4,500 self-only, $9,000 family) tax savings.
7. `calculate_aligner_monthly_payment` - Monthly payment and APR financing calculator (0% to 18% APR) across daytime and nighttime aligners.
8. `plan_aligners_by_date` - Which at-home clear aligner plans can finish before a target date (such as a wedding) in US, UK, CA, or AU.
9. `stack_2027_aligner_benefits` - Official 2027 US IRS Health FSA ($3,500; Rev. Proc. 2026-35) and HSA ($4,500 self / $9,000 family; Rev. Proc. 2026-24) benefit stacker with dental insurance or dental savings plans.
10. `compare_retainers_and_night_guards` - Direct-lab replacement clear retainers, custom teeth-grinding night guards, and anti-snoring mouthpieces across US, UK, CA, AU, and IE.
11. `check_aligner_quote` - Benchmark a written clinic Invisalign or clear-aligner quote against published clinic fees in the US, UK, Australia, or Ireland, estimating full-course cost when post-treatment retainers or APR financing are excluded. Evaluates quotes statelessly in memory (never stored or placed in any URL) and keeps clinical suitability with the dentist or orthodontist.
12. `calculate_all_in_aligner_cost` - Itemized 6-layer end-to-end treatment cost calculator for US & UK (kit/scan, aligners, published refinement fees, mandatory first retainer, replacement retainers, cash vs monthly financing premium, and 2027 US FSA $3,500 / HSA $4,500-$9,000 pre-tax savings).

## Connect in Cline, Claude Desktop, Cursor, Windsurf, or Any MCP Client

Add this remote Streamable HTTP server configuration (no API key or authentication required):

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
