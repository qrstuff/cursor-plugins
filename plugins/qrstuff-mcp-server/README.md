# QRStuff MCP Server Plugin for Cursor

Official Cursor plugin for [QRStuff](https://www.qrstuff.com/). Connects Cursor agents directly to the hosted QRStuff MCP server to generate, customize, and manage QR codes seamlessly in your AI workflows.

## What It Does

This plugin exposes QRStuff's full QR code generation and management API to Cursor AI agents:

- **25+ QR Code Types**: URLs, Plain Text, WiFi networks, vCard contacts, Email, SMS, Phone, Locations, and more.
- **Dynamic & Static QR Codes**: Generate static codes or editable dynamic QR codes with short URLs.
- **Custom Design & Styling**: Configure custom foreground, background, and finder pattern colors, error correction levels (L, M, Q, H), and output formats (`png`, `svg`, `pdf`, `eps`).
- **Scan Analytics & Tracking**: Retrieve scan counts, date-wise breakdowns, geographic locations, and device statistics for dynamic QR codes.
- **Project & Code Management**: List, search, retrieve, update, restore, or transfer QR codes and organized projects.

## Installation

### From Cursor Marketplace (Recommended)

Once listed in the official Cursor Marketplace, install with a single command:

```text
/add-plugin qrstuff-mcp-server
```

Or open **Cursor Settings** (`Ctrl+,` / `Cmd+,`) → **Plugins** / **Customize** → Search for **qrstuff** → Click **Install**.

### Local / Development Installation

To test or develop locally:

```bash
mkdir -p ~/.cursor/plugins/local
cp -r plugins/qrstuff-mcp-server ~/.cursor/plugins/local/
```

Restart Cursor to reload plugins.

## Configuration & Authentication

The plugin pre-configures Cursor to connect to the hosted QRStuff MCP endpoint:

```text
https://mcp.qrstuff.ai/mcp
```

- **Zero-Config Public Generation**: Standard QR code generation tools work out of the box with no API keys or configuration needed.
- **Account & Project Features**: To access your private QR codes, projects, and scan analytics, the MCP server handles authentication seamlessly via QRStuff OAuth 2.1. No API keys or secrets are stored in this repository.

## Example Agent Prompts

Once installed, ask Cursor agents in natural language:

- *"Generate a QR code for https://qrstuff.com with high error correction and SVG format."*
- *"Create a WiFi QR code for network 'OfficeGuest' with password 'Welcome2026'."*
- *"Show my QRStuff account overview and scan statistics for the last 30 days."*
- *"List all my QR codes in the Marketing project."*

## Support & Links

- Website: [qrstuff.com](https://www.qrstuff.com/)
- Documentation: [qrstuff.com/docs](https://www.qrstuff.com/)
- Plugin Repository: [github.com/qrstuff/cursor-plugins](https://github.com/qrstuff/cursor-plugins)

