# QRStuff MCP Server

Adds the hosted QRStuff MCP server to Cursor so agents can use QRStuff tools for QR code generation and related QRStuff workflows.

The plugin registers the `qrstuff` MCP server at:

```text
https://mcp.qrstuff.ai/mcp
```

After installing the plugin, restart Cursor and ask an agent to use QRStuff, for example:

> "Generate a QR code for https://qrstuff.com using QRStuff."
