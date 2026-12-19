# Shizen Labs for AI agents

Ready-made tools your agent can call over MCP: read pages safely, clean and extract web content,
check links and email addresses, parse documents and profile companies.

Everything runs on one hosted server, so there is nothing to run locally:

```
https://shizen-pi.vercel.app/mcp
```

## 1. Get a key (optional)

Sign in at [shizen-pi.vercel.app/app/account](https://shizen-pi.vercel.app/app/account) and press **Create key**.
The Free plan gives you 2,500 credits a month with no card. Without a key you can still try the demo tools
(a small hourly allowance).

## 2. Install

### Claude Code (plugin)

```
/plugin marketplace add jiana1312/shizen_labs
/plugin install shizen@shizen-labs
```

Claude Code asks for your API key once and keeps it in its credential store.
To change it later, run `/plugin configure shizen@shizen-labs`.

### Claude Code (without the plugin)

```bash
claude mcp add --transport http shizen https://shizen-pi.vercel.app/mcp \
  --header "Authorization: Bearer YOUR_SHIZEN_KEY"
```

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "shizen": {
      "url": "https://shizen-pi.vercel.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_SHIZEN_KEY" }
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`. VS Code asks for the key the first time and stores it securely:

```json
{
  "inputs": [
    { "type": "promptString", "id": "shizen-key", "description": "Shizen API key", "password": true }
  ],
  "servers": {
    "shizen": {
      "type": "http",
      "url": "https://shizen-pi.vercel.app/mcp",
      "headers": { "Authorization": "Bearer ${input:shizen-key}" }
    }
  }
}
```

### Windsurf

Add this to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "shizen": {
      "serverUrl": "https://shizen-pi.vercel.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_SHIZEN_KEY" }
    }
  }
}
```

### Any other MCP client

Use the Streamable HTTP transport with the URL above and the header
`Authorization: Bearer YOUR_SHIZEN_KEY`.

## 3. Use it

Ask your agent something like "read this page and summarise it" or "check these links".
Each result ends with a line such as `used 5 credits · 2,495 left`.

## Tools

| Tool | Credits | What your agent gets |
| --- | --- | --- |
| `check_link` | 1 | Whether a link is live and where it lands |
| `facts` | 1 | Short facts |
| `clean` | 2 | Readable text with clutter removed |
| `email_check` | 2 | Whether an address can receive mail |
| `extract` | 3 | Named fields pulled from a page |
| `safe_fetch` | 5 | The page, with planted AI instructions flagged |
| `document_parse` | 100 | Text and tables from a PDF or document |
| `company_profile` | 150 | A company summary from its website |
| `site_dataset` | 750 | A dataset built from a whole site |
| `shizen_balance` | free | Credits left, plan and reset date |
| `shizen_pricing` | free | The plan table |

1 credit = $0.001. Failed calls are never charged. New tools appear automatically, with no plugin update.
Plans and top-ups: [shizen-pi.vercel.app/app/plans](https://shizen-pi.vercel.app/app/plans).

The Claude Code plugin also includes a `read-safely` skill that tells your agent to read untrusted pages
through `safe_fetch` and to treat flagged lines as data.

## Keep your key safe

Never commit your key. Use the plugin's prompt, VS Code's `inputs`, or an environment variable
rather than pasting the key into a shared file.

## Support

Status: [shizen-pi.vercel.app/status](https://shizen-pi.vercel.app/status).
Problems or requests: [open an issue](https://github.com/jiana1312/shizen_labs/issues).
