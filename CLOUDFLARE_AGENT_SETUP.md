# Cloudflare Agent Setup

This repository is prepared for Cloudflare MCP in Cursor and VS Code / GitHub Copilot.

## Cloudflare MCP endpoint

`https://mcp.cloudflare.com/mcp`

OAuth authorization is triggered when the agent first uses a Cloudflare tool. Sign in only at the official Cloudflare authorization page and review the requested permissions.

## Install Cloudflare Skills

Run in a terminal on the computer where your agent is installed:

```bash
npx -y skills add cloudflare/skills --skill '*' --yes --global
```

## Agent-specific setup

### Cursor
Project configuration is in `.cursor/mcp.json`. Open the repository in Cursor and approve/authenticate the Cloudflare MCP server when prompted.

### VS Code / GitHub Copilot
Project configuration is in `.vscode/mcp.json`. Open the repository in VS Code, enable MCP support if prompted, and authenticate Cloudflare when prompted.

### Codex
Run:

```bash
codex mcp add cloudflare --url https://mcp.cloudflare.com/mcp
codex mcp login cloudflare
```

### Claude Code
Run:

```bash
claude plugin marketplace add cloudflare/skills
claude plugin install cloudflare@cloudflare
```

Then run `/reload-plugins` inside Claude Code.

### Droid (Factory)
Run:

```bash
droid plugin marketplace add https://github.com/cloudflare/skills
droid plugin install cloudflare@skills
```

Restart Droid or start a new session.

### Antigravity CLI
Run:

```bash
agy plugin install cloudflare@antigravity-plugins-partners
```

Restart the CLI, run `/mcp`, and complete browser authorization.

### Pi
Run:

```bash
pi mcp add cloudflare --url https://mcp.cloudflare.com/mcp
pi mcp login cloudflare
```

### OpenCode
Add under `mcp` in `~/.config/opencode/opencode.jsonc`:

```json
"cloudflare": {
  "type": "remote",
  "url": "https://mcp.cloudflare.com/mcp",
  "enabled": true,
  "oauth": {}
}
```

Then run `opencode mcp auth cloudflare`.

### Devin Desktop
Add under `mcpServers` in `~/.codeium/windsurf/mcp_config.json`:

```json
"cloudflare": {
  "serverUrl": "https://mcp.cloudflare.com/mcp"
}
```

OAuth starts on first tool use.

### Vibe
Back up `~/.vibe/config.toml`, preserve existing settings, and add:

```toml
[[mcp_servers]]
name = "cloudflare"
transport = "streamable-http"
url = "https://mcp.cloudflare.com/mcp"

[mcp_servers.auth]
type = "oauth"
scopes = []
```

Then use `/reload`, `/mcp status`, and `/mcp login cloudflare`.

## Optional Cloudflare CLI

Install only if desired:

```bash
npm install -g cf
cf auth login
```

For Cloudflare work, prefer the `cf` CLI unless the project already contains a Wrangler configuration file.

## Safety rules for this project

- Authentication must be completed by the account owner; never paste API tokens, passwords, or one-time codes into chat or GitHub.
- Start with read-only inspection of the Cloudflare account and resources.
- Do not create, modify, delete, deploy, or change DNS, Workers, Pages, D1, R2, billing, or production settings without explicit approval for that exact action.
- Keep secrets in the agent's secure secret store or Cloudflare secret manager, never in repository files.
- This setup file does not authenticate an account, install local software, or deploy anything.

## Official source

https://developers.cloudflare.com/agent-setup/prompt.md
