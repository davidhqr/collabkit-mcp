# CollabKit MCP & Agent Skill

Official Model Context Protocol (MCP) server and Agent Skill for [CollabKit](https://collabkit.me) — generate live creator media kits, estimate influencer & UGC sponsorship rates, search CollabKit's public creator directory, and generate branded creator intake portals for brands.

## Hosted MCP Endpoint

- **URL:** `https://collabkit.me/mcp` (Streamable HTTP, stateless JSON-RPC 2.0)
- **Auth:** None required (all 5 tools are free to use; `generate_media_kit` is rate-limited)
- **Tools:** `generate_media_kit`, `get_media_kit`, `estimate_sponsorship_rates`, `search_creators`, `generate_brand_portal`

## Install

### Claude Code
```bash
claude mcp add --transport http collabkit https://collabkit.me/mcp
```

### Cursor / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "collabkit": {
      "url": "https://collabkit.me/mcp"
    }
  }
}
```

### Agent Skill (`skills.sh`)
```bash
npx skills add davidhqr/collabkit-mcp
```
