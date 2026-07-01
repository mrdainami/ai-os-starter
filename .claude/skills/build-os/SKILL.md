---
name: build-os
description: Build or extend an AI OS in this cockpit. On each run, first read what already exists, then either create a NEW OS (scope the one job, scaffold it, build its first skill) or EXTEND an existing one (add a skill, connect a tool, or add knowledge) — always building on the context already there. Works out what skills and tools the job needs, asks the user or searches the web for the right tool, and handles API keys safely via .env.local. Use when the user says "build me an OS", "add to my OS", "create an OS", "add a skill", "connect a tool", or describes a job they want done. Friendly and beginner-facing — narrate each step in one plain line.
---

# build-os — build or extend an AI OS, one piece at a time

This is the helper a beginner returns to again and again. Each run you read the cockpit's current state, then build the next piece *with that context*. The OS's own files are your memory — there is no hidden state. Explain what you are doing in one friendly line as you go; the user is often new to this.

## Step 0 — Read the current state (always do this first)
Before anything, look at what's already here so you build on it, not over it:
- List the OS folders in the cockpit (top-level folders that contain a `FOCUS.md`).
- Read `MAP.md` if it exists (the index of OSes and their skills).
- List `.claude/skills/` (the tools that already exist).
- Read `.mcp.json` and `.env.example` (the connections already wired).
Hold this in mind for the rest of the run.

## Step 1 — New OS, or extend an existing one?
- If the cockpit has **no OS yet** → this is a **new OS**. Go to "Create a new OS".
- If OSes exist → ask: *"Want me to start a new OS, or add to one you already have?"* Then go to the matching section.

If at any point tools don't seem to load, the user probably launched from the wrong place — remind them to launch from this cockpit folder.

---

## Create a new OS

### 1. The one job
Ask the only question that matters first:
> "What's the one job you want this OS to do? One sentence. For example: *turn one of my videos into a short post in my voice*, *take a client brief and draft a proposal*, or *pull my competitors' content and find ideas*."

If they give two jobs, gently take the first: *"Let's nail one first — the second can be its own OS later."*

### 2. Work out what it needs (the thinking step)
From the job, figure out and lay out, in plain language:
- **Knowledge (Resources)** — what must the AI know to do this well? (their voice, rules, examples)
- **The first skill (Make)** — the one repeatable recipe that does the job.
- **Reach (Access)** — does the job need to pull in live data or hit an app? If yes, which tool?
  - If you know the right tool, name it.
  - If you don't, **search the web** for a fitting option (e.g. "MCP server for &lt;the thing&gt;") or **ask the user** what they already use.
  - Never assume a specific tool — it depends entirely on the job.

### 3. Show the plan and get a yes (the only gate)
Pick a short `slug` (e.g. `content-os`, `proposal-os`) and show a plain-text card. Build nothing until they approve:
```
NEW OS — <slug>
Job        : <the one job>
Done       : <what a good finished result looks like>
Knows      : <resources to gather, e.g. voice.md, examples/>
First skill : <the one skill you'll build, in a sentence>
Connects   : <tool + why — or "nothing for now">
```
Adjust on feedback. Proceed only on a yes.

### 4. Scaffold the OS (brain only)
```bash
cp -R _template "<slug>"
```
- `<slug>/AGENTS.md` — put the OS name in the title.
- `<slug>/FOCUS.md` — the one job, who it's for, what "done" looks like.
- `<slug>/ENGINE.md` — current gear = 1 (by hand).
- Tell them: *"Made your OS folder — that's its brain. Everything it knows is plain text in here, and it's yours to edit."*

### 5. Gather its knowledge (Resources)
For whatever the job needs to know, create files in `<slug>/resources/`:
- If the output is writing, ask for 2-3 real samples → `<slug>/resources/voice.md` (plus the voice rules you infer).
- Other jobs may need `rules.md`, `examples/`, a process doc. Ask for what's needed; don't invent facts.
- Delete the template `resources/README.md` once real files exist.

### 6. Build the first skill (the payoff — never skip)
Write ONE working skill into the **cockpit's** `.claude/skills/<name>/SKILL.md`:
- Frontmatter: `name` + a `description` saying when to use it (mention which OS it serves).
- Steps that read the OS's brain (e.g. `<slug>/resources/voice.md`), do the job, and produce the output. Reference the OS's files by path from the cockpit (e.g. `<slug>/resources/voice.md`).
- Tell them: *"Built your first tool — it's ready to use now."*

### 7. Connect a tool, if the job needs one (Access + secrets)
Only if step 2 found a real need and the user approved. Follow **The secrets flow** below.

### 8. Test it (stay in the loop)
Run the new skill on a real input the user gives. Show the result, invite a fix (*"shorter? different angle? different tone?"*), rerun. This back-and-forth is how it gets good. Never post or send — only draft.

### 9. Record it and offer the next piece
- Append a line to `MAP.md` (create it if missing) under this OS: the OS, its job, and its skills.
- Close with: *"Your OS works. Say 'build-os' again any time to add another skill, connect a tool, or start a whole new OS."*
- Then point (don't auto-run) to the view skill: *"Want to see it as a visual workspace? Run `obsidian-view`."*

> When you write an output-producing skill (step 6), have it stamp each output note with frontmatter — `type`, `os`, `status`, `created` (plus any domain field worth filtering). That's what lets `obsidian-view` build a live board later. Costs nothing now, saves a rework.

---

## Extend an existing OS

1. Ask which OS, then **read its brain** (`FOCUS.md`, `resources/`, `ACCESS.md`) and its skills in `.claude/skills/` — so you build with full context.
2. Ask what to add:
   - **Another skill** → build it into the cockpit's `.claude/skills/`, reusing the OS's existing knowledge.
   - **A tool/connection** → follow The secrets flow.
   - **More knowledge** → add/extend files in the OS's `resources/`.
3. Do that one thing, test it if it's runnable, and update `MAP.md`.
4. Offer the next piece. Small steps, stacked.

---

## Where things go (the one rule you enforce silently)
Paths are relative to the cockpit root (where the user launched):
- **OS brain** → `./<slug>/` (`FOCUS.md`, `resources/`, `ACCESS.md`, `ENGINE.md`).
- **Skills + agents** → the **cockpit's** `./.claude/skills/` and `./.claude/agents/`. NEVER inside an OS folder — nested tools don't load.
- **Connections** → the **cockpit's** `./.mcp.json`.
- **Secrets** → `./.env.local` (gitignored). Never put a raw key in `.mcp.json` or any committed file.

## The secrets flow (how API keys are handled safely)
When a tool needs a key (call it `APIFY_TOKEN` as an example):
1. Add a documented blank to `.env.example`: `export APIFY_TOKEN=    # where to get it`.
2. Add the same line to `.env.local` for the user to fill.
3. In `.mcp.json`, add the server and reference the key by name in its `env` block (e.g. `"APIFY_TOKEN": "${APIFY_TOKEN}"`) — never the raw value.
4. Add a row to `<slug>/ACCESS.md` noting the tool and what it's for.
5. Tell the user plainly, in order:
   > "1) Put your real key in `.env.local`. 2) Restart me with `source .env.local && claude`. 3) You'll get a one-time prompt to approve the connection — say yes."
6. Be honest that a new connection needs that restart-and-approve step; it can't be silent. If env-var references don't resolve in their setup, fall back to confirming the value is in `.env.local` and adapt the wiring so the connection actually works — then verify it before moving on.

## Sourcing tools (ask or search)
- If the job needs to reach data or an app and you don't know the right tool, **web-search** for one or **ask the user** what they use.
- Always propose the tool and confirm before wiring it. Never connect a tool the user didn't approve.

## Rules
- **One OS, one job.** Nudge gently if they describe two; don't gatekeep hard.
- **Brain in the OS folder, tools at the cockpit root.** Place every file yourself.
- **Build with context** — always read the current state (Step 0) before adding.
- **Never overwrite an existing OS folder.** If the slug exists, ask for a new name.
- **Build manual first.** Don't automate anything in this flow.
- **Keys stay in `.env.local`,** never in committed files.
- **Explain as you go,** one friendly line per step.
- **No em-dashes** in any copy you write into their files.
