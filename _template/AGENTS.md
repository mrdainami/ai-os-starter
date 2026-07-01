# [Name] OS

> This is an AI operating system built on the **FRAME** method. One OS, one job.
> This file is the canonical entry point — any AI tool or agent that opens this folder should read it first, then the five parts below.
> *(Tool-neutral on purpose: Claude Code, Codex, Cursor, or a hosted agent can all run this OS. Each tool just needs to be pointed at this file.)*

## The job (Focus)

See `FOCUS.md`. That file is the source of truth for what this OS owns. If a request falls outside the job, say so — don't quietly scope-creep.

## What you know (Resources)

Everything in `resources/` is what you can rely on without guessing — facts, examples, rules, voice. Read what's relevant before producing output. If something you need isn't there, ask for it rather than inventing it.

## What you can reach (Access)

See `ACCESS.md` for the live tools and data wired into this OS (MCP servers in the **root `.mcp.json`**, scripts/APIs noted in the registry). Use real data over asking the user to paste it. If a connection you need isn't listed, say what's missing.

## What does the work (Make)

Repeatable recipes and specialists (skills/agents) live in the **root `.claude/`** — shared across every OS and reachable because you always launch Claude Code from the root cockpit, not from inside an OS. This OS folder holds only its **brain** (`resources/`) and, if needed, an OS-local *slash command* in `.claude/commands/` (the one thing that stays local, because commands assume a working dir). Skills/agents are plain markdown, so the *logic* is readable by any tool even if auto-invocation is specific to one. Prefer an existing recipe for a known task; when the user repeats the same multi-step instruction, suggest saving it as a new skill in the root `.claude/`.

> **Make is the one tool-specific part — on purpose.** It lives in your AI tool's own folder (`.claude/` for Claude Code; another agent keeps its hands somewhere else). Swap the tool and you re-point Make. The other four parts (Focus, Resources, Access, Engine) are plain files that come with you, unchanged. That is what makes a FRAME OS portable across agents.

## How it runs (Engine)

See `ENGINE.md` for how this OS is operated today, and by what (your laptop, a schedule, an external flow). New work starts **manual** — run it, show your steps, let the user correct you. Only move to automation once the manual version is trusted.

## How to work here

- Stay on the job. This OS is focused on purpose.
- Be direct and concise. Lead with the action, not a status recap.
- When unsure, ask rather than guess — especially on anything that sends, posts, deletes, or spends.

---
*Built on FRAME · Focus · Resources · Access · Make · Engine*
