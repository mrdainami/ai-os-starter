---
name: obsidian-view
description: Turn any OS in this cockpit into a navigable Obsidian workspace — a cockpit HOME dashboard, a per-OS DASHBOARD note, light frontmatter on notes, and (only when the OS produces a stream of like-items) a Base board over its outputs. Works for any domain (content, sales, research, anything). Helps the user install/open Obsidian if they don't have it. Re-runnable any time to refresh. Use when the user says "obsidian-view", "make this viewable", "show it in Obsidian", "build my dashboards", or wants to see their OS as a workspace.
---

# obsidian-view — make any OS a navigable Obsidian workspace

Optional, tool-honest layer: the OS already works in just Claude/the terminal. This adds a *view* on top so the same folder opens as a clean, clickable workspace in Obsidian. It works for any domain because it keys off the shape every OS shares (a job, a brain, tools, outputs) — only the labels change.

Re-runnable: each run refreshes the dashboards and boards to match what's there now.

## Step 0 — Read the current state
- List the OS folders (top-level folders with a `FOCUS.md`).
- Read each OS's `FOCUS.md` and look at what it *produces* (a folder of outputs like `drafts/`, `leads/`, `briefs/`).
- Note any existing `HOME.md`, `DASHBOARD.md`, or `.base` files so you update rather than duplicate.

## Step 1 — Make sure Obsidian is available (help if not)
Be clear it's optional, then:
- Check if Obsidian is installed (on Mac, look for `/Applications/Obsidian.app`).
- **If missing:** tell the user it's a free app and give the two ways to get it:
  > "Obsidian is optional — your OS works without it. To see it as a workspace: download it free at obsidian.md, or run `brew install --cask obsidian` if you use Homebrew. Then: Open folder as vault → pick this cockpit → Trust."
  Don't force-install software; just point the way.
- **If present:** say so and continue.

## Step 2 — The always-on layer (stock Obsidian, no plugins)
This part is plain markdown, so it works even outside Obsidian. Build for every OS:

**a) Per-OS `DASHBOARD.md`** in each OS folder — *static links only* (so it never goes stale):
- The job (from `FOCUS.md`), links to the brain (`resources/…`), links to the skills that serve this OS, and a link to the board (if one exists).

**b) Cockpit `HOME.md`** at the root — the control tower:
- One line per OS: name → its job → link to its `DASHBOARD` and board.

**c) Light frontmatter** on the OS's output notes so they're filterable + graph-connected:
- `type:` (e.g. `draft`, `lead`, `brief`), `os:` (the slug), `status:`, `created:`, plus any domain field worth filtering (e.g. `company:` for a lead). Add it to existing outputs that are missing it.

Use `[[wikilinks]]` so navigation and the graph work.

## Step 3 — The board (a Base) — ONLY for a stream of like-items
This is the judgment call. Decide per OS:
- **Does this OS produce a repeating collection of similar things** (posts, leads, briefs, candidates)? → build a board.
- **Does it produce one-off artifacts** (a single strategy doc, a positioning page)? → **no board** — a board would just be empty clutter. Stop at the dashboard.

If a board fits, create an Obsidian **Base** in the OS folder (e.g. `content-os/drafts.base`):
- It **queries the folder live** (filters notes where `os` is this OS and `type` is its output) — so it updates itself, no hand-maintained list to drift.
- Group by the field that tells a story: content → `status`, sales → `stage`, hiring → `stage`.
- Columns = the few fields that matter for that domain (e.g. company / stage / last touch / next action).
- Use Obsidian's current Bases format. If the user's Obsidian is older or Bases are unavailable, fall back to a simple maintained markdown table note instead, and say so.

## Step 4 — Tell them how to look
- "Open this folder in Obsidian as a vault (it'll land on `HOME.md`). Click into an OS, a skill, or its board."
- Note the `.claude`/`.env` files stay hidden in Obsidian automatically — they'll just see the OS.

## Examples (how it flexes by domain)
- **content-os** → `drafts.base`, grouped by `status` (draft / approved / posted); columns: post, source, created.
- **sales-os** → `pipeline.base`, grouped by `stage` (new / contacted / replied / booked); columns: company, last touch, next action.
- **research-os** → `briefs.base`; columns: topic, date, sources, status.
- **brand-os** (one living doc) → dashboard only, **no board**.

## Rules
- **Optional + honest** — the OS works without Obsidian; never imply it's required.
- **Stream vs one-off** — only build a board when there's a repeating collection. Never force one.
- **Static links in dashboards, live queries in Bases** — so nothing drifts out of date.
- **Stock first** — the dashboard + frontmatter need no plugins; the Base is the one Obsidian-specific extra, and it degrades gracefully.
- **Don't move or rename** the user's existing notes; only add views + frontmatter.
- **No em-dashes** in any copy you write.
