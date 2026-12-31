# paperplane: send real mail from an AI agent

paperplane prints and mails USPS letters and certified mail from an MCP tool or API call. Letters from $0.99, no account needed, free sandbox.

**Remote MCP server (streamable HTTP, no API key):** `https://sendpaperplane.com/api/mcp`

## Install

Claude Code:

    claude mcp add --transport http paperplane https://sendpaperplane.com/api/mcp

Cursor, Cline, VS Code and other clients:

    { "mcpServers": { "paperplane": { "url": "https://sendpaperplane.com/api/mcp" } } }

## How it works

1. `quote_letter` returns the exact price and a single-use confirmation token.
2. `send_letter` mails it. A send is never the first call, and a person approves payment on a secure page. Add `sandbox: true` to rehearse with nothing mailed or charged.
3. `get_letter_status` tracks it.

## Links

- [Website](https://sendpaperplane.com) · [Docs](https://sendpaperplane.com/docs) · [Agent setup](https://sendpaperplane.com/docs/agents) · [Pricing](https://sendpaperplane.com/pricing)
- [Privacy](https://sendpaperplane.com/policy) · [Trust](https://sendpaperplane.com/trust)
- Support: help@sendpaperplane.com
