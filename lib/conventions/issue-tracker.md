# Issue tracker: local markdown

Issues and PRDs live as markdown files under `.scratch/`. No external tracker,
no PR-based triage queue.

## Layout

```
.scratch/
├── .gitkeep
└── <feature>/
    ├── PRD.md              what & why for the whole feature
    ├── map.md              Notes / Decisions-so-far / Fog  ← the handoff file
    └── issues/
        ├── 01-<slug>.md
        └── 02-<slug>.md
```

- One directory per feature.
- **Human entry point** is `.agent/handbook.md` — the spoken name → directory table.
  Users say `continue: billing`, never a path.
- Copy `.agent/_example/` to start a new feature.
- Triage state is a `Status:` line near the top of each issue file
  (see `triage-labels.md`).
- Conversation appends to the bottom under `## Comments`.

## map.md is the handoff file

**This is the load-bearing idea.** Tools cannot see each other's chat history, so the
only shared medium is a file. Decisions go in `map.md`, never in a machine-local temp
directory — those don't survive a change of machine or tool.

Three sections:

- **Notes** — where we are, what to do next, what to read first.
  If the feature's code lives outside this repo, say so **at the top**.
- **Decisions-so-far** — dated one-liners: what we settled and *why*.
  This is what the next agent reads to catch up.
- **Fog** — known unknowns. Feeds the "unknowns" bucket of the blockers command.

## Ticket lifecycle

- **Frontier** — scan `.scratch/<feature>/issues/` for files that are open, unblocked,
  and unclaimed. Lowest number wins.
- **Claim** — set `Status: claimed` and save *before* doing any work.
- **Block** — `Blocked by: NN, NN` near the top. Unblocked when all listed are resolved.
- **Resolve** — append the answer under `## Answer`, set `Status: resolved`, then add a
  one-line pointer to `map.md`'s Decisions-so-far.

## Logging is not ticketing

When the user asks to record what shipped, do **not** create an issue. Append one
section to the end of the repo's log file, matching `.agent/_example/log-entry.md`,
signed with the date and the tool's name.
