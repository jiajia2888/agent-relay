# Contributing

[中文见下 ↓](#贡献指南中文)

Thanks for looking. This project is small on purpose — it's a set of conventions and
one generator script, not a framework. That makes contributions easy to review and
easy to test.

## The most useful thing you can add: support for another agent

Right now `install.sh` generates entry files for Claude Code, Codex, Cursor, and
Antigravity. If you use Windsurf, Cline, Aider, Continue, Zed, Copilot Workspace,
JetBrains AI, or anything else — adding it is a small, self-contained PR.

**What we need to know about your tool:**

1. Which file does it read automatically when a conversation starts?
2. Does it need a specific location or frontmatter? (Cursor needs
   `.cursor/rules/*.mdc` with `alwaysApply: true`; others just read a root file.)
3. Does it also read a *global*, outside-the-repo config? If so, say so — that
   distinction matters, see design rule 5 in the README.

**How to add it:**

Open `install.sh`, find the `bridge` calls near the bottom of section 3:

```bash
bridge CLAUDE.md      "Claude"      "Claude"
bridge CODEX.md       "Codex"       "Codex"
bridge ANTIGRAVITY.md "Antigravity" "Antigravity"
```

Add one line for the common case (a plain root file). If your tool needs a special
path or frontmatter, copy the Cursor block above it instead.

Then update the tool table in both READMEs and in `lib/handbook.*.md`.

## How to test your change

There is a real test procedure — please run it rather than eyeballing the diff.

```bash
# 1. install into a throwaway repo, both languages
rm -rf /tmp/relay-check && mkdir -p /tmp/relay-check && cd /tmp/relay-check
git init -q && git commit -q --allow-empty -m init
/path/to/agent-relay/install.sh --lang en --new

# 2. confirm the entry file for your tool was generated and reads correctly
cat YOUR_TOOL_FILE.md

# 3. confirm refresh mode still works
echo "## test marker" >> .agent/rules.md
.agent/install.sh
grep -c "test marker" AGENTS.md    # must be 1

# 4. confirm the status page still generates
.agent/gen-now.py
```

If you changed rules or wording, also walk `lib/testing.en.md` in an actual agent —
especially **A2** (bare command must stop and ask) and **A7** (no command means no
log write). Those two catch most regressions.

## Design principles a PR should respect

These aren't style preferences — each came from a real failure. If your change
conflicts with one, that's fine, but say so in the PR and explain why.

1. **The skeleton must be committable.** Nothing load-bearing may live only in a
   working tree or a machine-local directory.
2. **Journals append; status overwrites.** Never add an append-only file that grows
   without an archiving story.
3. **No write-only files.** If you add a file, say which command reads it. If nothing
   reads it, it's pure cost.
4. **Anchor automation to `git`, not to a tool's turn loop.** Not every agent has a
   deterministic end-of-turn hook; every agent passes through `git commit`.
5. **Don't silently edit anything outside the target repo.** `install.sh` may *warn*
   about out-of-repo permissions; it must never change them.
6. **Generated files carry a "do not edit" banner** and must be reproducible by
   re-running `install.sh`.
7. **No network calls, no reading conversation transcripts, no telemetry.** Ever.

## Other welcome contributions

- **Translations.** The rules and handbook exist in `en` and `zh`. Adding a language
  means `lib/rules.<lang>.md`, `lib/handbook.<lang>.md`, `lib/testing.<lang>.md`, plus
  a case in `install.sh`.
- **Bug reports with a reproduction.** "My agent ignored the commands" is hard to act
  on; "Tool X, fresh conversation, said `status`, it edited files" is actionable.
- **Reports of rules that didn't hold.** If an agent found a loophole in the wording,
  that's the most valuable issue you can file — the wording is the product.
- **Docs.** If something in the README misled you, that's a bug.

## What's probably out of scope

- Turning this into an installable package or a daemon. It's meant to stay a directory
  you can read end to end in fifteen minutes.
- Recording conversations. Deliberately not doing this — see principle 7.
- Per-tool plugins or extensions. The whole point is that plain files work everywhere.

## Practical notes

- Shell is `bash`; Python is 3.8+ standard library only. **No dependencies.**
- Keep CJK-safe: never slice text with `cut -c` or `wc -m` — under a non-UTF-8 locale
  they cut by bytes and produce invalid UTF-8. Use Python for anything touching text.
- Commit messages: say *why*, not just *what*.

No CLA. By contributing you agree your work is MIT-licensed, same as the rest.

---

# 贡献指南（中文）

这个项目故意做得小 —— 它是一套约定加一个生成脚本，不是框架。所以贡献容易审，也容易测。

## 最有用的贡献：支持另一个 Agent

目前 `install.sh` 只为 Claude Code、Codex、Cursor、Antigravity 生成入口文件。
你如果用 Windsurf、Cline、Aider、Continue、Zed、Copilot Workspace、JetBrains AI
或别的工具，加一个是很小的、自成一体的 PR。

**需要说清你那个工具的三件事：**

1. 新对话开始时它**自动读**哪个文件？
2. 位置或 frontmatter 有硬性要求吗？（Cursor 必须是 `.cursor/rules/*.mdc` 且
   `alwaysApply: true`；多数工具只读根目录一个文件）
3. 它是否**还读仓库之外的全局配置**？如果读，务必说明 —— 这个区别很关键，
   见 README 的设计规则第 5 条。

**怎么加：**

打开 `install.sh`，找到第 3 节末尾的 `bridge` 调用：

```bash
bridge CLAUDE.md      "Claude"      "Claude"
bridge CODEX.md       "Codex"       "Codex"
bridge ANTIGRAVITY.md "Antigravity" "Antigravity"
```

普通情况（根目录一个纯文件）加一行就行。如果你的工具要特殊路径或 frontmatter，
照上面 Cursor 那段抄。

然后更新两个 README 和 `lib/handbook.*.md` 里的工具表。

## 怎么测你的改动

有一套真实的测试流程，**请真跑一遍**，不要只看 diff。

```bash
# 1. 装进一个一次性仓库
rm -rf /tmp/relay-check && mkdir -p /tmp/relay-check && cd /tmp/relay-check
git init -q && git commit -q --allow-empty -m init
/path/to/agent-relay/install.sh --lang zh --new

# 2. 确认你那个工具的入口文件生成了、内容对
cat 你的工具文件.md

# 3. 确认 refresh 模式没坏
echo "## 测试标记" >> .agent/rules.md
.agent/install.sh
grep -c "测试标记" AGENTS.md    # 必须是 1

# 4. 确认状态页还能生成
.agent/gen-now.py
```

如果你改了规则文本，还要在真实 Agent 里走一遍 `lib/testing.zh.md`，
**特别是 A2**（不带名字必须停下来问）和 **A7**（不说口令就不写流水）。
这两条能抓住绝大多数回退。

## PR 应当遵守的设计原则

这些不是审美偏好，每条都是踩出来的。你的改动如果和某条冲突，可以，
但请在 PR 里说明并解释原因。

1. **骨架必须能进 git。** 任何承重的东西都不许只活在工作区或本机目录。
2. **日记用追加，状态用覆盖。** 不要新增没有归档方案的追加式文件。
3. **不要只写不读的文件。** 加文件就要说明哪条口令会读它。没人读 = 纯成本。
4. **自动化的锚点选 `git`，不选某个工具的「每一轮」。** 不是每个 Agent 都有
   确定性的回合结束钩子，但每个 Agent 都会经过 `git commit`。
5. **不得擅自修改目标仓库以外的任何东西。** `install.sh` 可以**警告**仓库外的权限，
   但绝不能替用户改。
6. **生成的文件必须带「不要手改」的注释**，并且重跑 `install.sh` 能复现。
7. **不联网、不读对话记录、不做遥测。** 永远。

## 其它欢迎的贡献

- **翻译。** 规则和手册现有 `en`、`zh` 两份。加一种语言 =
  `lib/rules.<lang>.md` + `lib/handbook.<lang>.md` + `lib/testing.<lang>.md`
  再加 `install.sh` 里一个分支。
- **带复现步骤的 bug。**「我的 Agent 不认口令」很难处理；
  「工具 X，新对话，说了 `干到哪了`，它改了文件」才能动手。
- **规则被绕过的报告。** 如果某个 Agent 从措辞里找到了漏洞，这是**最值钱**的 issue ——
  措辞本身就是这个项目的产品。
- **文档。** README 哪句话把你带偏了，那就是 bug。

## 大概不在范围内

- 做成可安装的包或常驻进程。它就该是一个你十五分钟能从头读完的目录。
- 记录对话。**故意不做** —— 见原则 7。
- 各工具的插件/扩展。这个项目的意义正是：纯文件到哪都能用。

## 实务

- Shell 用 `bash`；Python 3.8+ 且只用标准库。**零依赖。**
- 注意中文安全：**绝不要**用 `cut -c` 或 `wc -m` 切文本 ——
  非 UTF-8 locale 下它们按字节切，会生成非法 UTF-8。碰文本一律用 Python。
- 提交信息写**为什么**，不只写改了什么。

没有 CLA。提交贡献即表示你的工作同样以 MIT 协议发布。
