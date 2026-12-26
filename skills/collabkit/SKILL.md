---
name: collabkit
description: Generate live creator media kits from TikTok, Instagram, YouTube, or UGC links, estimate influencer and UGC sponsorship rates, search published creators, and generate branded creator intake portals with CollabKit.
---

# CollabKit MCP

CollabKit (https://collabkit.me) helps influencers and UGC creators generate live media kits with verified stats, rate cards, and inquiry forms, and helps brands discover creators and launch branded creator intake portals.

## Connect

- **MCP endpoint:** `https://collabkit.me/mcp` (Streamable HTTP, stateless JSON-RPC 2.0)
- **Claude Code:**

  ```bash
  claude mcp add --transport http collabkit https://collabkit.me/mcp
  ```

- **Cursor / VS Code (`mcp.json`):**

  ```json
  {
    "mcpServers": {
      "collabkit": {
        "url": "https://collabkit.me/mcp"
      }
    }
  }
  ```

- No API key or authentication header is required.

## Tools

| Tool | Use | Auth |
|---|---|---|
| `generate_media_kit` | Generate a live hosted CollabKit media kit from a TikTok, Instagram, or YouTube handle/URL, or a UGC portfolio link/name. Returns `media_kit_url` and `demo_token`. | Free (rate-limited) |
| `get_media_kit` | Fetch a media kit's verified social stats, pricing packages, past brand collaborations, and inquiry link by `demo_token` or published `username`. | Free |
| `estimate_sponsorship_rates` | Calculate fair USD sponsorship or UGC rates (low/median/high/top bands, usage rights, whitelisting, exclusivity, and bundle packages). | Free |
| `search_creators` | Search CollabKit's public directory of published UGC creators and influencers by niche, platform, and creator type. | Free |
| `generate_brand_portal` | Generate a branded creator intake portal URL for a company domain (e.g. `glossier.com`) along with niche-matched creators from CollabKit's directory. | Free |
