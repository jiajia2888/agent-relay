# Domain docs

How an agent should consume this repo's documentation before touching code.

## Read these first

- **`docs/NOW.md`** — what the project is blocked on, one page. Generated; don't edit.
- **`CONTEXT.md`** — the glossary. Use its words.
- **`docs/CURRENT.md`** — current milestone, menu tree, main flows. Product *status*,
  not a glossary and not a journal. Update it in the same session when menus or main
  flows change.
- The shipping log — which day shipped what. **Not** a substitute for `CURRENT.md`,
  and not something to read wholesale while working.

Also useful for orientation:

- A project-structure doc, if this repo keeps one — module layout, routes, and
  **how to run locally**. Local-run instructions rot fastest; treat them with suspicion
  and fix them when they're wrong.
- `.scratch/<feature>/map.md` — in-flight work on one feature.

## Use the glossary's vocabulary

When your output names a domain concept — an issue title, a refactor proposal, a test
name — use the term as `CONTEXT.md` defines it. Don't drift to synonyms it explicitly
avoids.

If the concept isn't in the glossary, that's a signal: either you're inventing language
the project doesn't use (reconsider), or there's a real gap (note it).

## Keep paths honest

Documentation that points at files which no longer exist is worse than no
documentation — it sends every future agent on the same dead-end.

Two habits:

- When you move or delete a file, `grep` for its name across all docs **including ASCII
  directory trees and diagrams**. Searching only for backtick-quoted paths misses trees,
  and that is exactly how stale trees survive a reorganisation.
- Don't recommend a directory that is gitignored or only partly committed without
  saying so — a fresh clone won't have it.
