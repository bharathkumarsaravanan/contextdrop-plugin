# ContextDrop Plugin

**Persistent project memory across AI coding assistants.**

ContextDrop lets you save and retrieve project knowledge across AI coding sessions and compatible MCP clients without repeatedly copying context.

Connect to the remote MCP server:

`https://mcp.usecontextdrop.com/mcp`

## Demo

**22-second demo — ChatGPT → ContextDrop → Grok Build**

[Watch the demo on YouTube Shorts](https://youtube.com/shorts/1WiKeugPPB8)

## Supported Integrations

### Cursor

**One-click installation**

[Install ContextDrop in Cursor](https://usecontextdrop.com/docs/mcp/cursor?install=1)

**Manual configuration**

Add this to `~/.cursor/mcp.json` or your project's `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "contextdrop": {
      "url": "https://mcp.usecontextdrop.com/mcp"
    }
  }
}
```

### Gemini CLI

The repository includes a Gemini CLI extension configuration.

For manual MCP configuration, add this server entry to your Gemini CLI settings:

```json
{
  "mcpServers": {
    "contextdrop": {
      "httpUrl": "https://mcp.usecontextdrop.com/mcp"
    }
  }
}
```

### Other MCP-compatible clients

Clients supporting remote MCP connections over Streamable HTTP can connect using:

`https://mcp.usecontextdrop.com/mcp`

Follow the client's documentation for adding a remote MCP server.

## Repository Structure

- `.cursor-plugin/` — Cursor plugin manifest.
- `mcp.json` — Remote MCP server configuration.
- `gemini-extension.json` — Gemini CLI extension manifest.
- `LICENSE` — MIT License.

## Links

- [ContextDrop Website](https://usecontextdrop.com)
- [Documentation](https://usecontextdrop.com/docs)
- [Cursor Installation](https://usecontextdrop.com/docs/mcp/cursor?install=1)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
