# Command handbook (the human's page)

A handful of phrases below work the same in every agent. Rules for agents live in
`.agent/rules.md`; this file is the spoken-name lookup table plus your operating guide.

**You never need to remember a path, a `map.md`, or an issue number.** Not remembering
numbers is by design — the agent answers in plain words and keeps the bookkeeping.

---

## The ten commands

| You say | What you get |
| --- | --- |
| **`continue: <name>`** | Picks up a feature: finds where the last agent stopped, claims the next task |
| **`status`** (optionally `status: <name>`) | Progress: what's done, what's running, what's next |
| **`blockers`** | Three buckets: needs your call / ready to work / unknowns |
| **`log it`** | Records what shipped into the log file (signed, dated) |
| **`commit`** | Reads every change, groups it, **shows you the plan**, then commits |
| **`file a ticket: <name>`** | Turns "needs doing, not now" into a ticket. An item with no ticket does not exist |
| **`close the ticket: <name>`** | Walks the acceptance criteria → **marks done only with evidence** → refreshes `NOW.md` |
| *(automatic on handoff)* | Delivering a ticket **commits that ticket's files by itself** — no `commit` needed. Stops and lists the blockers if the tree is dirty |
| **`audit: <name> NN`** | Writes the verdict **into the ticket**, syncs `Status:` / map and commits — automatically, no second command |
| **`sync audit: <name> NN`** | Backfill only: a verdict from an old session that never landed. Normal audits skip it |

**Want the whole picture instantly?** Open `docs/NOW.md` — one page under 500 tokens,
regenerated after every commit. Nothing to maintain; **don't hand-edit it**.
`status` and `blockers` read it.

Nothing writes the log unless you say `log it`.
Git stays untouched unless you say `commit` — **except** for ticket handoff and audit
landing, and those commit only that ticket's own files.
`status` and `blockers` are strictly read-only.

> **`push` is always a separate ask.** Committing stays local.

### What the last three are for: surviving a tool switch

`file a ticket:` / `close the ticket:` fix *done-but-unrecorded*. With several tools on
one repo there is a second hole: **an audit verdict that lives only in one tool's chat
window** leaves the next tool looking at a ticket still marked `ready-for-audit`, with no
way to know it was already reviewed.

Splitting "produce the verdict" from "write it down" into two commands guarantees
somebody forgets the second one — so `audit:` writes the ticket, the status and the map
itself, and `sync audit:` is only a fallback.

**Handoff is defined by the repo's `Status:` + Comments, never by the chat log.**

### The minimum multi-tool loop

```
continue: <name>   → developer delivers, auto-commits, stops
audit: <name> NN   → auditor writes verdict + Status + map, auto-commits
(rework → continue: again;  pass → close the ticket: <name>)
```

**Name the ticket number** where you can (`audit: billing 08`) so nobody re-audits a tail
that is already closed.

---

## Feature name table

Fill this in as you create features. The left column is whatever you naturally say.

<!-- FEATURE-TABLE-START -->

| You can say (any of these) | Agent resolves to |
| --- | --- |
| billing / reconciliation / invoices | `billing-recon` |
| search / discovery | `search-revamp` |

<!-- FEATURE-TABLE-END -->

If what you said matches no row, the agent reads this column back and asks which one.
**It will not guess.**

---

## Three worked examples

### 1. Switching tools mid-feature

> You, in a **new Cursor conversation**: `continue: billing`

The agent should not ask you for anything. It should answer roughly like:

> Got it. Last state: the reconciliation page is split into tabs, platform tagging
> shipped, model auto-registration is live. One ticket left — three image-pricing
> corrections verified against real invoices but not yet applied. Start on that?

**If it asks you for a path, the skeleton isn't loaded** — see troubleshooting below.

### 2. Asking where things are

> You: `status`

Whole project: each feature package's state plus recent commits.
Narrow it with `status: billing`.

### 3. Asking what's stuck

> You: `blockers`

Three buckets, listed **separately**:

1. **Needs your call** (`needs-info`) — it can't decide for you, so it lays out options
2. **Ready to work** (`ready-for-agent`) — say the word and it starts
3. **Unknowns** (Fog) — things nobody has thought through yet

---

## Verifying it actually works

**You must open a new conversation.** The skeleton is injected at conversation start;
a window that was already open doesn't count.

Short version below; the full script with per-step file expectations is in
`.agent/testing.md`.

### A — cross-tool handoff (the core scenario)

1. In **tool A**, new conversation: `continue: <feature>`
   - ✅ restates progress, claims a ticket, **never asks you for a path**
   - ❌ asks "which directory?" / "please provide the file path"
2. Let it work, then say `log it`
3. Close it. In **tool B**, new conversation: `status: <feature>`
   - ✅ can describe what tool A just finished — because it went into `map.md`,
     not into a chat log
   - ❌ "I don't know what was done previously"

### B — read-only commands

Ask `status` then `blockers` in the same conversation.
- ✅ two different answers, and `git status` shows **no file changed**
- ❌ same answer, or files were modified

### C — the log stays quiet

Let it do some work, and **don't** say `log it`.
- ✅ the log file is untouched
- ❌ it wrote an entry on its own

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Cursor ignores the commands | rule not injected | check `.cursor/rules/agent-relay.mdc` exists, and start a **new** conversation |
| Claude Code ignores them | started outside the repo | launch it from the project directory |
| Codex ignores them | it reads `AGENTS.md`, not `CODEX.md` | check `AGENTS.md` is intact |
| An entry file looks wrong | someone hand-edited a generated file | run `.agent/install.sh` to regenerate |
| `docs/NOW.md` missing | fresh clone, not generated yet | run `.agent/gen-now.py` |
| Everything gone on another machine | hooks aren't versioned | after `git pull`, run `.agent/install.sh` once |

---

## Starting a new feature

Copy `.agent/_example/` to `.scratch/<short-name>/`, then **in the same session** add a
row to the table above. `_example` is a template — never claim tickets in it.

## Moving the skeleton to another project

```bash
cp -r .agent /path/to/other-project/
cd /path/to/other-project && .agent/install.sh --new
```

`--new` scaffolds the empty project files and clears the feature table.

## Why some files sit in the repo root

`AGENTS.md`, `CLAUDE.md`, `CODEX.md`, `ANTIGRAVITY.md`, `GEMINI.md`, and
`.cursor/rules/agent-relay.mdc` are where they are because **each tool hard-codes that
path**. They are all **generated** by `.agent/install.sh` and carry a "do not edit"
banner.

To change a rule: edit `.agent/rules.md`, then re-run `.agent/install.sh`.
If you edit a generated file by mistake, re-running restores it.
