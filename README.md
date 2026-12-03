# Unlimited Email Finder MCP server

Find work email addresses from ChatGPT, Claude, Cursor or any MCP client, on a fixed monthly plan. Every plan is
unlimited; plans differ only in speed.

Give it a person's name and their company domain, and it returns the work address it finds for them.

- Endpoint: `https://mcp.unlimitedemailfinder.com/mcp` (streamable HTTP)
- Sign-in: OAuth 2.1 with dynamic client registration
- Official MCP Registry: `com.unlimitedemailfinder/unlimitedemailfinder`
- Website: https://unlimitedemailfinder.com
- Docs: https://unlimitedemailfinder.com/docs

## Connect

**Claude**: Settings, Connectors, Add custom connector, URL `https://mcp.unlimitedemailfinder.com/mcp`, then sign in
and approve.

**ChatGPT**: Settings, Apps and Connectors, Advanced, Developer mode, Create, URL
`https://mcp.unlimitedemailfinder.com/mcp`.

**Claude Code**:

```bash
claude mcp add --transport http unlimited-email-finder https://mcp.unlimitedemailfinder.com/mcp
```

**Cursor, Windsurf, VS Code and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "unlimited-email-finder": {
      "url": "https://mcp.unlimitedemailfinder.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does | Read only |
| --- | --- | --- |
| `find_email` | Finds the work address of one person from their name and company domain | no |
| `start_bulk_find` | Starts a list of people as a background job | no |
| `get_job` | Job status and counts, plus paged results | yes |
| `get_usage` | Your plan and speed | yes |
| `health` | Whether the service is up | yes |
| `search` | Help articles and jobs by id | yes |
| `fetch` | Full help article or job summary by id | yes |

No tool deletes anything, and no tool spends money: every plan is a fixed price.

## Things to ask

- "Find the email of Maya Chen at amazon.com."
- "Here are 30 people with their companies. Find their work emails."
- "Find emails for every row in this CSV and give me the ones you found."

## Plans

Every plan is unlimited. Plans differ only in how many people per minute you can look up. Details on
https://unlimitedemailfinder.com/pricing.

## Privacy and terms

- Privacy: https://unlimitedemailfinder.com/privacy
- Terms: https://unlimitedemailfinder.com/terms
