# Playwright MCP Server Setup for Claude Code (VS Code)

## Problem

The Playwright MCP server was configured in `~/.claude/settings.json` under `mcpServers` but never launched. No Playwright tools appeared in Claude Code, and no errors were logged. The server binary was never executed.

## Investigation Summary

### What we ruled out

| Hypothesis | Test | Result |
|---|---|---|
| Wrong command (`node @playwright/mcp@latest`) | Ran it live | Fails — `node` treats package name as a file path |
| `@playwright/mcp` not installed | `npm list -g` | Confirmed not installed |
| `npx` approach | `npm install -g` | Permission denied on `/usr/local/lib` |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` suppressing MCP | Removed flag, tested | Made no difference |
| VS Code Playwright extension MCP server | Checked pipe/process tree | Wired via stdio pipes to Playwright extension only — Claude has no access |
| `chat.mcp.discovery.enabled: vscode: true` | Added setting, reloaded | Made no difference — that setting is for VS Code Copilot, not Claude Code |
| `mcpServers` in `~/.claude/settings.json` | Wrapper script test | **Binary never executed** — this key is silently ignored by Claude |

### Root cause 1: Wrong config file

Claude Code stores MCP server configuration in **`~/.claude.json`** under `projects["<project-path>"].mcpServers` — not in `~/.claude/settings.json`.

The `mcpServers` key in `~/.claude/settings.json` is never read by Claude. Putting the config there has no effect and produces no error.

**Proof:** `claude mcp list` returned "No MCP servers configured" while the entry existed in `settings.json`. After running `claude mcp add`, which writes to `~/.claude.json`, `claude mcp list` immediately showed the server as connected.

### Root cause 2: Wrong install location (permissions)

`npm install -g @playwright/mcp` failed with `EACCES` because `/usr/local/lib/node_modules` is owned by root. The fix is to redirect npm's global prefix to a user-writable directory.

### Root cause 3: Architectural gap with VS Code Playwright extension

The `ms-playwright.playwright` VS Code extension spawns `playwright-mcp` as a child process connected via stdio pipes. This server is a private resource of that extension — Claude Code has no pipe, socket, or gateway connection to it. The two extensions cannot share MCP servers.

## Solution

### Step 1 — Fix npm global install permissions

```bash
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
npm install -g @playwright/mcp
```

This installs the binary at `~/.npm-global/bin/playwright-mcp`.

### Step 2 — Register the MCP server with Claude

Run this from within the project directory (or with the project open in VS Code):

```bash
claude mcp add playwright ~/.npm-global/bin/playwright-mcp -- --browser chrome
```

This writes the correct entry to `~/.claude.json` under the project's key:

```json
{
  "projects": {
    "/path/to/your/project": {
      "mcpServers": {
        "playwright": {
          "type": "stdio",
          "command": "/Users/<you>/.npm-global/bin/playwright-mcp",
          "args": ["--browser", "chrome"],
          "env": {}
        }
      }
    }
  }
}
```

### Step 3 — Verify

```bash
claude mcp list
# playwright: /Users/<you>/.npm-global/bin/playwright-mcp --browser chrome - ✓ Connected
```

Restart VS Code. In the new session the Claude log will show:

```
MCP server "playwright": Successfully connected (transport: stdio) in ~150ms
MCP server "playwright": Connection established with capabilities: {"hasTools":true,...}
```

## Verification (live)

After completing the steps above, the following tools were invoked successfully in Claude Code VS Code:

- `mcp__playwright__browser_navigate` — navigated to `https://example.com`
- `mcp__playwright__browser_snapshot` — returned live DOM snapshot with page title "Example Domain"
- `mcp__playwright__browser_close` — closed the browser

## Key facts for future reference

- **Do not** add MCP servers to `~/.claude/settings.json` — the `mcpServers` key there is ignored.
- **Do** use `claude mcp add` which writes to `~/.claude.json`.
- The Playwright VS Code extension's MCP server is not accessible to Claude Code — they use separate processes with no shared channel.
- `chat.mcp.discovery.enabled` in VS Code settings controls Copilot chat MCP discovery, not Claude Code.
- `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` does not affect MCP server startup.
