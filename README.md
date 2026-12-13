# ContextDrop Plugin

Persistent shared project memory across Cursor, Claude Code, Claude Desktop, and other MCP clients via remote Streamable HTTP (`https://mcp.usecontextdrop.com/mcp`).

## Quick Setup

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "contextdrop": {
      "url": "[https://mcp.usecontextdrop.com/mcp](https://mcp.usecontextdrop.com/mcp)"
    }
  }
}