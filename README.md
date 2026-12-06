<p align="center"><img src="icon.png" width="96" alt="PeekRank"></p>

# PeekRank MCP server

**SEO and AI visibility for your AI agent.** Ask Claude, ChatGPT, Cursor or any MCP client where your site ranks, which
keywords to go after, what changed this week, and whether ChatGPT, Gemini, Google AI Mode and Perplexity mention your
brand. It answers from your own [PeekRank](https://peekrank.io) data, and can run fresh research within limits you set.

- **Remote server:** `https://app.peekrank.io/mcp` (streamable HTTP)
- **Sign-in:** OAuth 2.1 with your PeekRank account. No API key to copy; you pick the workspace and what the agent may
  do (read only, or also run billed tools), and you can disconnect any time.
- **51 tools:** projects and rankings, keyword research, domain overview, backlinks and gaps, site audits, AI visibility
  (prompt tracking, share of voice, AI sources, AI Overviews), reports and workspace settings.
  Full list: [docs.peekrank.io/reference/mcp-tools](https://docs.peekrank.io/reference/mcp-tools/)
- **Official MCP Registry:** `io.peekrank/peekrank`
- **Price:** free to start, with $1 of data every month and no card. After that you pay only for the data you use, from
  a prepaid balance. Read-only tools are always free. [Pricing](https://peekrank.io/pricing/)

This repository holds no application code. It is the public home of PeekRank's MCP server listing: `server.json` (the
registry entry), the icon and the setup below. The service itself runs at app.peekrank.io.

## Connect

### Any client, one command

```bash
npx add-mcp https://app.peekrank.io/mcp -g -n peekrank
```

Sets PeekRank up in every assistant on your computer (Claude Code, Codex, Cursor, VS Code, Windsurf, Gemini CLI and
more) with [add-mcp](https://github.com/neon-solutions/add-mcp). Each one asks you to sign in the first time.

### Claude (web, desktop and mobile)

[Customize → Connectors](https://claude.ai/customize/connectors) → **Add custom connector** → name it PeekRank, paste
`https://app.peekrank.io/mcp` → **Connect** and sign in.

### ChatGPT

Settings → Security and login → **Developer mode** on. In **Plugins**, click **+**: name PeekRank, URL `https://app.peekrank.io/mcp`,
authentication OAuth. Sign in and approve.

### Claude Code

```bash
claude mcp add --transport http --scope user peekrank https://app.peekrank.io/mcp
claude mcp login peekrank
```

### Codex

```bash
codex mcp add peekrank --url https://app.peekrank.io/mcp
```

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=peekrank&config=eyJ1cmwiOiJodHRwczovL2FwcC5wZWVrcmFuay5pby9tY3AifQ%3D%3D), or in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "peekrank": { "url": "https://app.peekrank.io/mcp" } } }
```

### VS Code (GitHub Copilot)

[Install in VS Code](vscode:mcp/install?%7B%22name%22%3A%22peekrank%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//app.peekrank.io/mcp%22%7D), or:

```bash
code --add-mcp '{"name":"peekrank","type":"http","url":"https://app.peekrank.io/mcp"}'
```

### Other clients

Add `https://app.peekrank.io/mcp` as a streamable HTTP server. PeekRank uses the standard MCP sign-in (OAuth 2.1 with PKCE, dynamic client
registration and client ID metadata documents), so the client opens the sign-in by itself. For scripts and CI, a
workspace owner can create an API key instead.

Step-by-step guide for every client: [docs.peekrank.io/ai/connect](https://docs.peekrank.io/ai/connect/)

## Try asking

- "How are my keywords doing this week, and what moved?"
- "Find keyword ideas for my site in Spain with low difficulty."
- "Which of my rivals' backlinks am I missing?"
- "Does ChatGPT mention my brand when people ask for a rank tracker?"

## Also

- CLI: `npx peekrank` ([npm](https://www.npmjs.com/package/peekrank))
- Docs: [docs.peekrank.io](https://docs.peekrank.io) · For agents: [docs.peekrank.io/llms.txt](https://docs.peekrank.io/llms.txt)
- Privacy: [peekrank.io/privacy](https://peekrank.io/privacy) · Terms: [app.peekrank.io/terms](https://app.peekrank.io/terms)
- Support: info@peekrank.io

## License

The files in this repository are MIT licensed. PeekRank, the service, is not open source.
