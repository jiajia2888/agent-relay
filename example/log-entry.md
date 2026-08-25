# Log entry shape (reference only — never paste this into the real log)

Status: wontfix

When the user says `log it`, append this shape to the **END** of the repo's log file.
That file and no other. Never insert in the middle, never edit history.

Every entry needs **date + one sentence + the name of the tool that wrote it**.

```markdown
### YYYY-MM-DD — <one sentence a user would recognise>

YYYY-MM-DD  <what changed, from the user's point of view>. - Claude

**1. <Change the user can see> (COMPLETED)**
- What it does, and where in the product you can click it
- Files: `path/to/file`
```

Signatures — several tools may write on the same day:

- `2026-08-19  Product images can export as a long strip. - Claude`
- `2026-08-19  Reconciliation page split into tabs. - Cursor`
- `2026-08-19  Enabled the three cron jobs. - Codex`

## Do not

- Write to any path outside this repo. Other projects keep their own logs.
- Record it in a second place "as well" — two copies will disagree eventually.
- Put journal entries into the product-status doc.
- Open a `.scratch/` issue for a log entry. Logging is not ticketing.
- Write things that aren't done yet as COMPLETED.
- Omit the signature. No `- ToolName` tail means the entry is malformed.
