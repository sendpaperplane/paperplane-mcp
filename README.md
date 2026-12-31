<a href="https://sendpaperplane.com"><img src="https://raw.githubusercontent.com/sendpaperplane/paperplane-mcp/main/assets/banner.jpg" alt="paperplane: send real mail from an AI agent. A hand holding an airmail envelope against a blue wall." width="100%"></a>

# paperplane: send real mail from an AI agent

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sendpaperplane-paperplane-mcp-296bd684/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sendpaperplane-paperplane-mcp-296bd684)

paperplane prints and mails USPS letters and certified mail from an MCP tool or API call. No account needed, a free sandbox, and one all-in [price](https://sendpaperplane.com/pricing) shown before anything prints.

## Add to Claude

[**Add paperplane from the Claude directory**](https://claude.ai/directory/paperplane). It works in Claude on the web, desktop and mobile, with nothing to paste.

## Other clients

**Remote MCP server (streamable HTTP, no API key):** `https://sendpaperplane.com/api/mcp`

Claude Code:

    claude mcp add --transport http paperplane https://sendpaperplane.com/api/mcp

Cursor, Cline, VS Code and other clients:

    { "mcpServers": { "paperplane": { "url": "https://sendpaperplane.com/api/mcp" } } }

## How it works

1. `quote_letter` returns the exact price and a single-use confirmation token.
2. `send_letter` mails it. A send is never the first call, and a person approves payment on a secure page, unless you pass a prepaid credit code. Add `sandbox: true` to rehearse with nothing mailed or charged.
3. `get_letter_status` tracks it.

## Links

- [Website](https://sendpaperplane.com) · [Docs](https://sendpaperplane.com/docs) · [Agent setup](https://sendpaperplane.com/docs/agents) · [Pricing](https://sendpaperplane.com/pricing)
- [Privacy](https://sendpaperplane.com/policy) · [Trust](https://sendpaperplane.com/trust)
- Support: help@sendpaperplane.com
