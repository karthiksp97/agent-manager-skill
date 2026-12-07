# agent-manager-skill

A Claude skill suite that helps managers with day-to-day work. Tasks they write are saved to Todoist.

## Setup: Todoist connector
The skill ships `.mcp.json` pointing at Todoist's hosted MCP server (`https://ai.todoist.net/mcp`).

- **Claude Code:** `claude mcp add --transport http todoist https://ai.todoist.net/mcp`, then run `/mcp` and authenticate with your Todoist account (OAuth).
- **Claude Desktop / claude.ai:** Settings → Connectors → add custom connector with the same URL.

No API token is stored in this repo.
