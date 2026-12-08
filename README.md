# main thing MCP Server

Connect your [main thing](https://mainthing.social) workspace to Cursor and other MCP clients.

This repository is **public documentation and registry metadata** for the hosted MCP endpoint. Server implementation and API logic are **private** and run on Main Thing infrastructure.

## Hosted MCP URL

```json
{
  "mcpServers": {
    "main thing": {
      "type": "http",
      "url": "https://mainthing-backend.onrender.com/mcp"
    }
  }
}
```

After adding the server, call **`get_access`** once in chat to approve the connection in your browser (same flow as [mainthing.social](https://mainthing.social)).

## Cursor plugin (recommended)

Install the thin plugin from [Main-Thing-Social/cursor-plugin](https://github.com/Main-Thing-Social/cursor-plugin) (marketplace when listed) so Cursor shows the logo and bundles the MCP config.

## MCP Registry

See [docs/REGISTRY.md](./docs/REGISTRY.md). Registry name: `io.github.Main-Thing-Social/mcp`.

## Tools (read-only)

Patterns, performance, strategy, posts, A/B tests, and weekly summary — see product docs on mainthing.social.