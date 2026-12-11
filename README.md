# Dawloom MCP server

A free, hosted MCP server with no sign-in. It gives AI assistants eight tools for documents, websites, email setup, and AI model data.

- **Endpoint:** `https://dawloom.com/mcp` (Streamable HTTP)
- **Sign-in:** none. Each IP address has a rate limit.
- **Registry name:** `com.dawloom/mcp` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.dawloom/mcp)
- **Docs:** https://dawloom.com/developers/

[![Dawloom MCP connector](https://glama.ai/mcp/connectors/com.dawloom/dawloom/badges/score.svg)](https://glama.ai/mcp/connectors/com.dawloom/dawloom) [![mcptry](https://mcptry.com/badge/com.dawloom/mcp)](https://mcptry.com/servers/com.dawloom/mcp)

On [Glama](https://glama.ai/mcp/connectors/com.dawloom/dawloom), you can browse the tools, see the quality score, and test the server online before you add it to your client.

This repository holds the listing and the setup instructions. The server runs on dawloom.com. Its source code is not in this repository.

## Tools

All tools are read-only. They do not change data in your accounts.

| Tool | What it does |
|---|---|
| `convert_document` | Converts doc, docx, odt, pdf, ppt, pptx, rtf, epub, xls, xlsx, ods, odp, and csv files to GitHub-flavored Markdown. |
| `read_image_metadata` | Reads EXIF, IPTC, and XMP metadata and the GPS location from an image. |
| `check_mcp_server` | Tests a public remote MCP server the way a client does, and returns a report card. |
| `check_ai_crawlers` | Checks if the crawlers of OpenAI, Anthropic, Perplexity, Google, and Microsoft can read a web page. |
| `check_launch_readiness` | Runs pre-launch checks on a website or a web app, for example one built with Lovable, Bolt, v0, Replit, or Cursor. |
| `check_app_security` | Checks a live web app for common security mistakes, for example API keys in the JavaScript. |
| `check_email_setup` | Checks the SPF and DMARC records of a domain, and tells why email can go to spam. |
| `lookup_ai_models` | Gives the current Claude, GPT, and Gemini API models, with prices, context windows, and retirement dates. |

## Add the server to your client

### Claude Code

```bash
claude mcp add --transport http dawloom https://dawloom.com/mcp
```

### Claude (web and desktop)

1. Open **Settings**, then **Connectors**.
2. Select **Add custom connector**.
3. Enter the name `Dawloom` and the URL `https://dawloom.com/mcp`.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dawloom": {
      "url": "https://dawloom.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "dawloom": {
      "type": "http",
      "url": "https://dawloom.com/mcp"
    }
  }
}
```

### Other clients

Use the URL `https://dawloom.com/mcp` with the Streamable HTTP transport and no authentication.

## REST API and web tools

Each tool also has a REST endpoint under `https://dawloom.com/api/v1/` and a web page under https://dawloom.com/tools/. The [developer portal](https://dawloom.com/developers/) lists them.

## Privacy and terms

- Files that you send to `convert_document` are converted in memory and deleted when the request ends. See the [privacy policy](https://dawloom.com/privacy/).
- [Terms of service](https://dawloom.com/terms/)

## Support

Email support@dawloom.com, or open an issue in this repository.

Dawloom is an AI-native software development agency. See https://dawloom.com.
