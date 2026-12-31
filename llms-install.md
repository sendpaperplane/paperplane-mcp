# Install paperplane (for AI agents)

This is a remote MCP server. There is nothing to build or run, and no API key.

In Claude (web, desktop or mobile), add it from the Claude directory: https://claude.ai/directory/paperplane

In any other client, add this to the MCP settings:

    { "mcpServers": { "paperplane": { "type": "streamableHttp", "url": "https://sendpaperplane.com/api/mcp" } } }

Test it by calling quote_letter, then send_letter with `sandbox: true` (nothing is mailed or charged).
