# Triage labels

Five canonical roles. Record the active one on a `Status:` line near the top of each
issue file, e.g. `Status: ready-for-agent`.

| Label | Meaning |
| --- | --- |
| `needs-triage` | Nobody has evaluated this yet |
| `needs-info` | **Waiting on a human decision or missing information** |
| `ready-for-agent` | Fully specified; an agent can pick it up unattended |
| `ready-for-human` | Requires a human to implement |
| `wontfix` | Will not be actioned |
| `claimed` | Someone is working on it right now |
| `resolved` | Done; `## Answer` section explains what happened |

## How the status page uses them

`docs/NOW.md` groups open tickets into three buckets:

- **Needs your call** ← `needs-info`
- **Ready to work** ← `ready-for-agent`, `claimed`
- **Unknowns** ← the Fog section of each `map.md` (not a label)

`resolved` and `wontfix` disappear from the page. That is the entire maintenance
story — you never edit the status page, you change a `Status:` line.

## Readiness is not priority

These labels describe **whether a ticket is actionable**, not **whether it is urgent**.
Two tickets can both be `needs-info` while one blocks everything and the other can wait
a quarter.

If you need priority, add a separate `Priority:` line and keep it to three values
(`now` / `next` / `later`). More buckets than that and you spend longer sorting than
doing. Don't overload `Status:` with both meanings.
