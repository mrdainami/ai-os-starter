# Access — what this OS can reach

> **A in FRAME.** The live tools, data, and systems this OS connects to. Without Access, an OS can only talk. With it, an OS can act.

## Connected

| Tool | What it's for | How it's wired | Notes |
|---|---|---|---|
| [e.g. Gmail] | [send + read mail] | [MCP / script / API] | [auth status, scope] |

## How to wire a connection

- **MCP server** — add it to the **root `.mcp.json`** (you launch Claude Code from the root cockpit, so that's the config that loads). Then add a row to the table above so this OS knows what it can reach.
- **Script / API** — drop a script in a `scripts/` folder and note it above. Use when there's no MCP for the tool.

When you add a connection, add a row here so the next person knows what's plugged in.

## Wishlist

[Tools you want to wire but haven't yet — keeps the next step visible.]
