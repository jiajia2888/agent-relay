## What and why / 改了什么、为什么

<!-- Say why, not just what. / 写为什么，不只写改了什么。 -->

## Tested / 测过了

<!-- Please actually run these, don't just eyeball the diff.
     请真跑一遍，不要只看 diff。 -->

- [ ] Installed into a throwaway repo: `install.sh --lang en --new`
- [ ] Same with `--lang zh`
- [ ] Refresh mode still works (edit `.agent/rules.md`, re-run `.agent/install.sh`,
      confirm the change reached `AGENTS.md`)
- [ ] `.agent/gen-now.py` still generates a valid page
- [ ] If rules/wording changed: walked **A2** and **A7** of `lib/testing.*.md`
      in a real agent

## Design principles / 设计原则

- [ ] Nothing load-bearing lives only in a working tree or machine-local directory
- [ ] No new append-only file without an archiving story
- [ ] Every new file is read by some command (no write-only files)
- [ ] Nothing outside the target repo is modified (warnings are fine)
- [ ] Generated files carry the "do not edit" banner and are reproducible
- [ ] No network calls, no transcript reading, no telemetry
- [ ] No new dependencies; CJK-safe text handling (no `cut -c` / `wc -m`)

<!-- Conflicting with a principle is allowed — just say which, and why. -->
