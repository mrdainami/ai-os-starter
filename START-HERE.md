# Start here — your AI OS

This folder is your **AI OS cockpit**. It starts almost empty. You talk to an AI agent (Claude Code, Cursor, Codex — any of them) and, in about 20 minutes, end up with a real OS that does one job for you, in your voice. Then you keep stacking: more skills, more tools, more OSes.

> **What's an AI OS?** Just a **folder you talk to.** It holds your *context* (what makes the AI sound like you — plain text files you own), your *tools* (little skills that do jobs), and your *connections* (apps it can reach). You build it up one piece at a time.

## The only rule
**Always open your AI tool *inside this folder* — the cockpit.** Not above it, not inside a sub-folder. This is home base. Everything is reachable from here, and nothing is reachable if you launch somewhere else.

- Claude Code: open a terminal, `cd` into this folder, run `claude`.
- Cursor: *Open Folder* → pick this folder → open the chat.

## Do this
1. Open your AI tool here (see above).
2. Type: **`build-os`** (or just say *"build me an OS"*).
3. Answer its questions in plain language.

The agent interviews you, works out what your OS needs, sets everything up in the right place, builds your first tool, and tests it with you. You don't need to understand the folders — it handles that.

## Keep building
Run **`build-os`** again any time to:
- add another **skill** to an OS,
- **connect a tool** (it'll tell you exactly how to add the key safely),
- or start a **whole new OS**.

Each run builds on what's already there. That's how this grows from one job into a whole system, one piece at a time.

## See it as a workspace (optional)
Want your OS to be something you can look at and click around, not just talk to? Run **`obsidian-view`** — it builds a dashboard (and a board, where it makes sense) and helps you open the folder in **Obsidian**, a free app. Your OS works fine without it; this is just the nice visual layer.

## If a tool needs an API key
Some connections (e.g. pulling data from an app) need a key. Your keys live in **`.env.local`**, which is private and never shared. `build-os` tells you the exact line to add and how to load it. You never paste keys into a shared file.

---

### What's in this folder (the agent handles all of it)
- `build-os` — the helper that builds and extends your OS (in `.claude/skills/`).
- `_template/` — the blank OS skeleton the helper copies for each new OS.
- `.mcp.json` — where app connections are stored.
- `.env.example` / `.env.local` — where API keys are documented / kept private.
- Your OS folders appear here as you create them (e.g. `content-os/`).
