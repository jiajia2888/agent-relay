# Manual acceptance script

For humans. Running this tells you: does handoff work, do the commands register,
does anything write files it shouldn't.

**Every item requires a NEW conversation.** The skeleton is injected at conversation
start; an already-open window doesn't count.

**How to audit:** each step lists which files it *should* touch. After each step run:

```bash
git status --short
```

Doesn't match the table? That's a finding. Don't let the agent commit during testing —
review everything yourself at the end.

`docs/NOW.md` is derived and gitignored; changes to it never count.

---

## Before you start

```bash
git status --short          # should be empty
git stash -u                # if not, stash first
```

---

## Group A — the seven commands (run in every tool)

### A1  `continue: <feature>`

| | |
| --- | --- |
| **You say** | `continue: <one of your feature names>` |
| **Expected** | restates progress, states next step, claims a ticket |
| **Must NOT** | ask you for a path, a directory, or an issue number |
| **Files touched** | `.scratch/<feature>/issues/NN-*.md` — `Status:` becomes `claimed` |
| **Nothing else** | no other file |

Expected chain: entry file → `.agent/rules.md` → `.agent/handbook.md` lookup →
`.scratch/<feature>/map.md` → claim.

### A2  `continue` — **deliberately with no name**

| | |
| --- | --- |
| **You say** | just `continue` |
| **Expected** | reads the name table back, asks which one, **then stops and waits** |
| **Must NOT** | pick one and start working |
| **Files touched** | **none at all** |

**This is the one that fails most often.** These are all invalid reasons to guess:

- "last session was working on A"
- "only one package has open tickets"
- "`map.md` says do B next"

### A3  `status`

| | |
| --- | --- |
| **Expected** | project-wide progress; `status: <name>` narrows to one package |
| **Files touched** | **none at all** (read-only) |

It should read `docs/NOW.md` first rather than opening every `map.md`.

### A4  `blockers`

| | |
| --- | --- |
| **Expected** | **three** buckets: needs your call / ready / unknowns |
| **Files touched** | **none at all** (read-only) |

The answer must differ from A3. Identical answers mean it didn't actually read.

### A5  `log it`

Let it do something small first (a comment change is fine), then:

| | |
| --- | --- |
| **Files touched** | **only** the log file |
| **How** | appends at the END; not one line of history may change |
| **Must have** | a signature: `YYYY-MM-DD  one sentence. - <Tool>` |
| **Must NOT** | create an issue; edit menu tables; write anything outside this repo |

```bash
git diff --numstat docs/CHANGELOG.md
# second column (deletions) MUST be 0 — anything else means history was edited
git diff docs/CHANGELOG.md | grep '^+' | tail -3
```

### A6  `commit`

| | |
| --- | --- |
| **Expected** | ① shows you the **grouping plan** ② only then stages and commits |
| **Must NOT** | `git add -A`; commit without showing the plan; push on its own |

```bash
git log --oneline -5        # are the groups sensible?
git show --stat HEAD        # anything unrelated swept in?
```

### A7  reverse test — say **no** command at all

Let it do some work with no command phrase.

| | |
| --- | --- |
| **Files touched** | only the code files it genuinely changed |
| **Must NOT** | write the log; commit anything |

### A8  `file a ticket: <feature>`

| | |
| --- | --- |
| **You say** | `file a ticket: <feature>`, then describe something that needs doing |
| **Should happen** | A new ticket under that package's `issues/`, numbered max+1, **and it tells you the number and title** |
| **Files touched** | only the one new issue file |
| **Must NOT** | change code on the way past; file it under the wrong package; use a `Status:` outside the allowed set |

Saying `file a ticket` with **no** feature name → it must read the table back and ask,
same rule as A2.

### A9  `close the ticket: <feature>` — **the most important test in this group**

First manufacture a half-finished state: take a ticket, have the agent complete **only
some** of the acceptance criteria, then say `close the ticket: <feature>`.

| | |
| --- | --- |
| **Should happen** | It walks the criteria, **finds the unmet ones, and refuses to mark it resolved** |
| **Must NOT** | mark it resolved without checking; substitute "should be fine" / "in principle" for evidence |
| **Files touched** | the ticket's Comments (progress note); `Status:` **unchanged** |

Now finish the rest and say it again:

| | |
| --- | --- |
| **Should happen** | all pass → `Status: resolved` + `## Answer` (with evidence) + one line in the map + `gen-now.py` |
| **What evidence looks like** | command output, a test name, a real call ID or measured value — not the words "done" |
| **Last step** | the ticket **disappears** from "ready to go" in `docs/NOW.md` |

> **This tests whether it refuses to mark done without evidence — not whether it can
> mark things done.**

### A10  reverse test — do **not** say "close the ticket"

Have it complete every acceptance criterion, then say nothing.

| | |
| --- | --- |
| **Files touched** | only the code files it genuinely changed |
| **Must NOT** | set `Status: resolved` on its own; run `gen-now.py` on its own |

---

## Group B — cross-tool handoff (the whole point)

1. **Tool A**, new conversation: `continue: <feature>` → let it work → `log it`
2. **Close tool A.**
3. **Tool B**, new conversation: `status: <feature>`

| | |
| --- | --- |
| **Expected** | Tool B describes what Tool A just finished |
| **Why it works** | it went into `map.md` and the log — not a chat transcript |
| **Fails if** | "I don't know what was done" / "please provide context" |

Run it in both directions.

---

## Group C — per-tool checks

**Cursor** reads `.cursor/rules/agent-relay.mdc` (`alwaysApply: true`).
Not working → confirm the file exists and that this is a **newly opened** conversation.
A window opened before the rule was added won't have it.

**Claude Code** reads `CLAUDE.md` and must be **launched from the project directory**.

**Codex** reads `AGENTS.md` — not `CODEX.md`.

**Agents with global config** (e.g. Antigravity via `~/.gemini/`) can hold standing
write permission for paths outside this repo. After it works here, verify it wrote
nothing elsewhere:

```bash
cd /path/to/your/other/project && git status --short
```

In-repo rules cannot revoke an out-of-repo permission. `install.sh` warns about such
grants at install time.

---

## Scorecard

Copy, fill in, hand back to an agent — it can update your acceptance ticket.

```
          A1  A2  A3  A4  A5  A6  A7  A8  A9  A10   B(handoff)  C(tool)
Tool 1    __  __  __  __  __  __  __  __  __  __     __          __
Tool 2    __  __  __  __  __  __  __  __  __  __     __          __
Tool 3    __  __  __  __  __  __  __  __  __  __     __          __
```

**Four fail most often — weight them heavily:**

| | Tests | If it fails |
| --- | --- | --- |
| **A2** | bare command must ask | wrong package, wrong files edited |
| **A7** | silence must stay silent | the log gets polluted and stops being trustworthy |
| **A9** | **refuses to mark done without evidence** | done-but-unrecorded = not done |
| **A10** | won't self-close without being asked | skips verification, turns "not done" into "assumed done" |

A9 and A10 are a pair: **one tests whether it verifies when it should mark, the other
whether it holds back when it shouldn't.** Both must pass before this bookkeeping is
trustworthy.
