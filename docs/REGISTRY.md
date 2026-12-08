# MCP Registry (remote server)

Registry name: **`io.github.Main-Thing-Social/mcp`** (matches `name` in `server.json`).

## Prerequisites

1. **Public GitHub:** `Main-Thing-Social/mcp` (this repo)
2. **Hosted MCP** responds at `https://mainthing-backend.onrender.com/mcp`
3. **GitHub login** with org access: `mcp-publisher login github`

## Publish

```bash
brew install mcp-publisher
cd mcp   # this repository
mcp-publisher validate
mcp-publisher publish
```

Verify:

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=Main-Thing-Social/mcp"
```

The Cursor install surface is [`Main-Thing-Social/cursor-plugin`](https://github.com/Main-Thing-Social/cursor-plugin); publish registry metadata from **this** `mcp` repo (same pattern as [supabase/mcp](https://github.com/supabase/mcp)).