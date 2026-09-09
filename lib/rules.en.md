# Agent rules (single source of truth)

Every agent working in this repo follows this file. The entry points in the repo root
(`AGENTS.md`, `CLAUDE.md`, `CODEX.md`, `ANTIGRAVITY.md`, `GEMINI.md`,
`.cursor/rules/*.mdc`) are **generated from this file by `.agent/install.sh`** —
never hand-edit them. Edit this file, then re-run install.

## Skeleton vs project content

| | Where | Portable? |
| --- | --- | --- |
| **Skeleton** (this mechanism) | `.agent/` | copy the whole directory |
| **Project content** | `CONTEXT.md`, `docs/CURRENT.md`, the shipping log, `.scratch/<feature>/` | no |

## Read before you work (same for every tool)

Do not rely on the previous conversation. Read these, then change code:

0. **`docs/NOW.md`** — what the whole project is blocked on, one page under 500 tokens.
   **Read this first.** Do not hand-edit it (generated; your edits get overwritten) —
   fix the source instead: an issue's `Status:` line, or a `map.md` Fog entry.
   It is not committed. **If it is missing, run `.agent/gen-now.py`.**
1. **`CONTEXT.md`** — the glossary. Use its words; don't invent synonyms.
2. **`docs/CURRENT.md`** — current milestone, menus, main flows (product *status*).
3. Continuing a feature → command 1 below.
4. Project layout / how to run locally → whatever this repo's structure doc says.
5. "What shipped on which day" → the shipping log. It keeps only recent months;
   older entries are archived. **Do not read it wholesale while working** — for
   status read `CURRENT.md`, for blockers read `NOW.md`.

Starting a new feature: copy `.agent/_example/` to `.scratch/<short-name>/`, write the
PRD first, then split it into issues, and add a row to the table in the handbook.

## Material handed to you goes in `reference/`, and stays out of git

Documents the user drops on you — vendor invoices, a partner's integration guide,
exported data — **all go in this project's `reference/`**. `install.sh` adds that
directory to `.gitignore`; it is **not committed**.

Two reasons:

1. **It usually carries things that should not enter git** — invoice line items,
   account identifiers, unit prices, someone else's internal field names.
2. **It expires in bulk** — change vendors and the whole folder is void. Leaving it
   in the repo only makes people think it is still authoritative.

**What you keep is the conclusion, not the original.** Distil the numbers, rates and
decisions into `docs/` or the feature package's `map.md` / `PRD.md`, **and write down
where they came from and when** (e.g. "derived from the 2026-05 vendor invoice"). Then
"where did this number come from?" is answerable three months later, and losing the
original costs you nothing.

**Features whose code lives outside this repo:** the skeleton exists once, here, but
some features are implemented elsewhere (another repo, a server, a generated output
directory). Those packages **must state the code location at the top of their
`map.md`**. Tracking them here is correct, not a filing mistake.

---

## The ten commands

The human memorizes a handful of phrases. Path lookup and status aggregation are your
job. The full table lives in `.agent/handbook.md`.

The first five are about **doing the work**. The last two are about **recording it**,
and they are not optional garnish — without them this whole scheme fails in a way that
is very hard to notice: the code gets written, committed, and pushed, but nobody edits
the issue's `Status:` line, so `docs/NOW.md` keeps listing it as pending.
**Done-but-unrecorded is indistinguishable from not done** — and it is worse, because
it looks like progress.

**Never ask the user for a path, a `map.md`, or an issue number.** Not remembering
numbers is by design. Describe the thing in plain words; put the number at the end of
a sentence at most.

### 1. `continue: <name>`

1. Open `.agent/handbook.md`, resolve the spoken name to a directory.
2. Read `.scratch/<dir>/map.md`, then claim the lowest-numbered open issue.
3. Restate "where we stopped + what I'm about to do" **before** touching anything.

**A bare `continue` with no name must stop and ask.** Read the "you say" column back
to the user, ask which one, and **wait**.

None of these are acceptable reasons to guess:

- ❌ "Last session was working on A, so they probably mean A" — you cannot see the last
  session, and progress in `map.md` is not a statement of present intent.
- ❌ "Only one package has open tickets" — they may want to start something new, or
  reopen something you think is finished.
- ❌ "`map.md` says 'do B next'" — that is advice for whoever picks it up, not an order
  from the user right now.

A name that matches no row: same thing — read the table, ask, don't guess.

### 2. `status` (optionally `status: <name>`)

Read-only. Unqualified: **read `docs/NOW.md` first** (whole picture on one page), then
open a specific `map.md` only if detail is needed. Qualified: report just that
package's "where we are" and "do next". **Change nothing.**

### 3. `blockers`

Read-only. **Read `docs/NOW.md` first** — it is already grouped. Expand from
`.scratch/*/issues/*.md` and the Fog sections only if asked. Answer in three buckets:

1. **Needs the user's call** (`needs-info`) — lay out the options; do not choose for them.
2. **Ready to work** (`ready-for-agent` / `claimed`)
3. **Unknowns** (Fog)

**Change nothing.**

### 4. `log it`

See the next section. Without this phrase, do not write the log.

### 5. `commit`

**Do not touch git unless you hear this.** Finished work stays in the working tree;
the human decides when to close it out.

When you do hear it:

1. `git status` + `git diff` — read **everything**, including changes other tools or
   other sessions left behind.
2. Group **logically** — one group = one thing you can state in a sentence. Not by file
   type. **Never `git add -A`.**
3. **Show the grouping to the user before committing.**
4. Stage each group with explicit paths. Write commit messages that say *why*, not just
   *what*.
5. Before committing, scan for: secrets, large files, **and other people's unfinished
   work**.
6. **`push` is always a separate ask.** Committing is not publishing.

Two failures this rule exists to prevent:

- Files staged earlier by a `git rm --cached` sat in the index and got swept into the
  first unrelated commit. → hence step 4: stage explicit paths, never trust leftover
  index state.
- A tool committing on its own swept up a file another session had deliberately left
  uncommitted pending a human decision. → hence step 5: identify whose work it is.

### 5b. Auto-commit on handoff (the one exception)

The **only** exception to rule 5. When a development tool **completes delivery of a
ticket within one session**, it must commit before the session ends, **without** waiting
for `commit`. All three conditions must hold:

1. The ticket's `Status:` is now `ready-for-audit` (re-delivery after rework counts).
2. The ticket has a `## Handoff` section listing **the files this ticket changed**
   (exact paths).
3. The package's `map.md` signal now points at the auditor.

**Guardrails — violate any one and you must not commit; list what is blocking and stop:**

- Only `git add`: the Handoff file list + that ticket's `issues/*.md` + the related `map.md`
- If `git status` still shows **modified or untracked files not on that list**:
  **do not commit** — that is a dirty tree holding someone else's work
- **Never** `git add -A` / `git add .`
- **Do not push.** **Do not write the log** (the log still only answers to `log it`)
- Message format: `feat|fix|docs|test(<spoken name>): one sentence (handoff)`

After committing, say one line in chat: the commit hash + "you can call `audit:` now".

> **Why break rule 5 at all:** when several tools share one repo, delivering without
> committing leaves the next tool looking at a half-edited working tree — it cannot tell
> what is *finished* from what is *mid-flight*. The price of the exception is paid by the
> guardrails: **commit only this ticket's files, and stop dead on a dirty tree.**

### 6. `file a ticket: XXX`

Put a "needs doing, but not now" item **into the data source** instead of leaving it in
the chat.

1. Translate the spoken name to a directory via `.agent/handbook.md`. No match → read the
   table back and ask. **Never guess.**
2. Create `.scratch/<dir>/issues/NN-*.md`, numbered max+1, shaped like the tickets
   already in that directory.
3. Required: `Type:` / `Status:` / `Blocked by:` / `## Parent` / `## What to build` /
   `## Acceptance criteria`.
4. `Status:` must be one of `needs-triage` / `needs-info` / `ready-for-agent` /
   `ready-for-human` / `wontfix` (see `lib/conventions/triage-labels.md`).
5. **Write down why it took until now to notice.** This is not decoration — it decides
   whether the next one of these gets caught earlier.
6. File the ticket, **write no code**. Acting on it is what the next `pick up: XXX` is for.

> **An item with no ticket does not exist.** `docs/NOW.md` only reads issue `Status:`
> lines — a gap you have described a hundred times in chat is invisible to the next
> session unless it was filed.

### 7. `close the ticket: XXX`

**This is the step most easily skipped, and the most damaging when it is.**

When you hear it:

1. Open the ticket and go through `## Acceptance criteria` **item by item**.
2. **Verify against evidence, not memory**: grep the code, run the test, quote a real log
   line. **An item you cannot verify stays unchecked.**
3. All pass → `Status: resolved`, and append an `## Answer` covering:
   - what was actually done (**say plainly where it deviated from the plan, and why**)
   - the evidence (command output, test name, a real call ID or measured value)
   - what is left over (if anything — do not pretend there is nothing)
4. Any item failing → **do not mark it resolved.** Leave the failures unchecked and put
   the progress in Comments.
5. In the same session, add one line to the map's Decisions-so-far — that is what the
   next tool picks up.
6. Run `gen-now.py` and confirm the ticket **actually disappeared** from "ready to go"
   in `docs/NOW.md`.

> **Finishing the code and marking it resolved on the way past is not closing a ticket.**
> The entire value is in step 2. Marking without verifying just converts "not done" into
> "assumed done", which is harder to catch.

This rule comes from a real incident: two tickets were coded, committed and pushed, but
nobody edited the `Status:` line. A fresh session asked "where are we?" and `NOW.md`
dutifully listed them under "ready to go". The derived file was not broken — nothing was
feeding it.

### 8. `audit: XXX NN` — the verdict must land in the repo

`audit` is not a chat reply. The moment the auditor reaches "pass / rework" it must write
the verdict back into the repo **before replying to the user** — no second command
required. The only landing spots:

| What | Where (the only place) |
| --- | --- |
| Full verdict, evidence, unmet items, next step | end of `## Comments` in `issues/NN-*.md` |
| Machine state for the next tool | that ticket's `Status:` / `Audit-Round:` / `Last-Audit:` |
| Whose turn it is | the package's `map.md` signal |

**Never** create an `audit.md`, a chat summary, or a handoff outside the repo. One
verdict, one location.

1. Resolve the name; the ticket number is whatever the user named. Only fall back to the
   lowest-numbered `ready-for-audit` ticket if they gave none.
2. Fix the audit scope: prefer the ticket's last Handoff / the handoff commit.
3. Check **real code, tests and logs** against `## Acceptance criteria` and the repo's
   conventions.
4. Append a section to the ticket whose heading carries date, auditor, verdict and round.
   The body is at most five points: **verdict / evidence / unmet items / next step /
   what you could not run this round**.
5. Sync the machine signals:
   - **Rework** → `Status: ready-for-agent`, bump `Audit-Round` / `Last-Audit`, point
     `map.md` at the developer.
   - **Pass** → stay `ready-for-audit`; state in both the ticket and the map that it
     passed and can be closed. **Do not** mark `resolved` on the human's behalf — that is
     still command 7.
6. Run `gen-now.py` so the next tool does not read a stale state.
7. Under rule 5b's guardrails, stage **only the ticket's issue file and its map** and
   auto-commit: `docs(<spoken name>): audit NN landed`.
   **Do not stage product code, do not push, do not write the log.**
8. The final reply must carry the commit hash. If files outside the ticket are dirty,
   still land the verdict but **do not commit** — and list what is blocking it.
   "Audit complete" on its own is not an acceptable reply.

> **Atomicity:** verdict, ticket status and map signal are written in the same pass.
> Giving the verdict only in chat, or editing only `Status:`, or writing only Comments —
> each of those is an unfinished audit. The next tool reads the repo, **not the chat log**.

### 8b. `sync audit: XXX NN` — backfill and disaster recovery only

Not the second half of a normal audit. Use it in exactly two cases: ① a verdict from an
old session that never landed in the repo; ② an audit that explicitly reported "could not
write" because of permissions or a tool interruption.

1. If the ticket's last Comments block is already this round's audit and `Status:` / map
   agree, reply "already landed, nothing to do" and stop.
2. Otherwise backfill the existing verdict in rule 8's format, sync `Status:` / map, and
   refresh `NOW.md`.
3. Auto-commit under the same guardrails: `docs(<spoken name>): backfill audit NN`.
   No push, no log.

> **Why a safety net is needed at all:** splitting "produce the verdict" from "write it
> down" into two separate commands guarantees somebody forgets the second one, and the
> next tool seeing a stale `ready-for-audit` can only conclude nobody has reviewed it. So
> the normal path closes in one step and this command exists purely as a fallback.

---

## The shipping log

**Do not write it every turn.** Without the phrase, leave the log file alone.

When the user says `log it` (or similar): don't open an issue, don't edit the menu
tables — write **only** the log file:

1. Match the shape in `.agent/_example/log-entry.md`.
2. **Append one section at the end.** Never edit history, never insert in the middle.
3. **Always sign it**: `YYYY-MM-DD  one sentence. - <ToolName>`.
4. If menus or main flows also changed, update `docs/CURRENT.md` in the same session.

**Write only this repo's log file. Never write to any path outside this repo.**

Other projects keep their own logs — this repo's rules don't govern them, and nothing
here should be mirrored into them. Likewise don't write a parallel chat summary,
`walkthrough`, or any other file "just to have a copy". One event recorded in two
places will disagree eventually.

> This happened once: a tool wrote this repo's content into another project's log.
> The cause wasn't bad judgment about content — its **global** config had standing
> write permission for that path, and its global instructions didn't repeat this rule.
> **Rules inside a repo cannot stop permissions installed outside it.**

## When requirements change

Do all three in the same session, before writing code:

1. Update `.scratch/<feature>/PRD.md` (or open a new issue; mark dead ones `wontfix`).
2. Update the matching menu or diagram in `docs/CURRENT.md` (mark superseded flows
   "deprecated + date").
3. If a term changed, update `CONTEXT.md`.

A large pivot means a **new milestone** in `docs/CURRENT.md`, with the old section
moved to a history area.

## Issues and labels

- Issues are local markdown under `.scratch/<feature>/`; no external PR triage queue.
  See `.agent/conventions/issue-tracker.md`.
- Five canonical labels (`needs-triage`, `needs-info`, `ready-for-agent`,
  `ready-for-human`, `wontfix`) on a `Status:` line inside each issue file.
  See `.agent/conventions/triage-labels.md`.
- Domain docs layout: see `.agent/conventions/domain.md`.

When continuing across tools, write decisions into that feature's `map.md`.
**Do not write them to a machine-local temp directory** — those don't survive a change
of machine or tool, which defeats the entire point.
