# Installing InvisibleBraces MCP Server in Cline

InvisibleBraces is a public, zero-authentication, read-only remote MCP server (Streamable HTTP). No local build, API key, or environment variable is required.

## Configuration

Add the following entry to Cline MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "invisiblebraces": {
      "url": "https://invisiblebraces.co/api/mcp",
      "type": "streamableHttp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Verification

Send a `tools/list` request or ask Cline:

> "How much does Invisalign cost in London, and what are the cheapest direct-lab replacement retainers in the UK?"

The server exposes 10 read-only tools covering clear aligner brands, city Invisalign fees, 2027 US FSA/HSA benefit stacking, monthly financing, and direct-lab replacement retainers, night guards, and anti-snoring mouthpieces.

- Server Card: https://invisiblebraces.co/.well-known/mcp/server-card.json
- OpenAPI 3.1 Spec: https://invisiblebraces.co/openapi.json
- Documentation: https://invisiblebraces.co/assistants
