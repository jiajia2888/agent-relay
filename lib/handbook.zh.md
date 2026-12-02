# 口令手册（人只看这一个文件 · v2）

下面这几句话，在 Cursor / Claude Code / Codex / Antigravity 里说都一样，换电脑拉下 Git 也一样。
给 Agent 的完整规则在 `.agent/rules.md`，本文件是**口语↔目录对照表 + 你的速查手册**。

**你不需要记路径、不需要记任务编号。** Agent 用大白话回你，路径翻译是它的事。

---

## 六条核心口令（+ 一条可选）

| 你说 | 你会得到什么 |
| --- | --- |
| **`接着干：×××`** | 自动读交接卡与任务清单，复述「停在哪 + 下一步 + 怎么测」再动手 |
| **`干到哪了`**（可加 `：×××`） | **纯只读**：报全项目或单个功能的进度、已做了啥、怎么测 |
| **`有什么问题`** / `卡在哪` | **纯只读**：列出等你拍板的 `[!]` 项、阻塞项与健康提醒 |
| **`复核：×××`**（可选） | 换另一个 Agent 做轻量把关：只拦 P0/P1、最多 2 轮，结论落交接卡 |
| **`收口：×××`** | 跑整包端到端测试 → 把最终功能写进 `docs/FEATURES.md` → 整包归档进 `archive/` |
| **`提交`** / `收一下` | 列一眼全部改动（点名在途文件）→ 一次提交（钩子自动拦密钥/大文件）→ push 单独问 |
| *`加流水`*（可选） | 仅当你喊这句时，才往 `docs/里程碑流水.md` 末尾追加一条带署名的日记 |

**想一眼看全局？** 打开 `docs/NOW.md`（≤500 tok，每次提交后自动刷新，**不要手改**）。
**想看项目现在有哪些功能？** 打开 `docs/FEATURES.md`。
**换了电脑想知道怎么跑、怎么测？** 打开 `docs/VERIFY.md`。

> 默认不说「提交」不碰 git；不说「加流水」不写流水；`push` 永远单独问一次。
> `干到哪了` / `有什么问题` 是**纯只读**的，不会动你任何文件。

### 跨工具 / 跨设备最小闭环

```text
电脑 A / Claude：接着干：×××   → 开发并自测打勾 → 更新 HANDOFF.md → 提交 & push
电脑 B / Codex ：git pull → 干到哪了 / 复核：×××（可选，只拦 P0/P1）
全部跑通后     ：收口：×××     → 跑整包端到端测试 → 更新 FEATURES.md → 归档进 archive/
```

---

## 功能对照表（只列 `.scratch/active/` 里正在干的）

开了新功能就往这儿加一行；`收口` 归档后把对应行删掉或划掉，表永远保持清爽。

<!-- FEATURE-TABLE-START -->

| 你可以这么说（任选其一） | Agent 翻译成 |
| --- | --- |
| 账单 / 对账 / 供应商 | `active/billing-recon` |
| 搜索 / 检索改版 | `active/search-revamp` |

<!-- FEATURE-TABLE-END -->

说的词对不上任何一行，**或光说「接着干」没带名字** → Agent 会把上面这列念给你，问「接着哪个？」并停住等回答，**绝不瞎猜**。

---

## 三个真实例子

### 例 1：换工具或换电脑接着干

> 你（在 **Cursor / Codex 新对话**里）：`接着干：账单`

Agent 应该直接回类似：

> 读到了。上次停在：对账页已拆页签、模型自动登记已跑通。
> 下一步：修正三处生图单价。做完后的验证方式：`go test ./billing/...` + 用 5 月账单样本核对差额为 0。我开始改？

**它问你要路径 = 骨架没生效**，看下面排查表。

### 例 2：让另一个 Agent 轻量复核

> 你（在 **Codex 新对话**里）：`复核：账单`

Codex 按 `HANDOFF.md` 的 `## 怎么测` 核完代码和测试，把结论直接覆写回 `HANDOFF.md`：
- 有 P0/P1 漏洞才打回；P2/P3 只提一句建议不阻断；最多 2 轮，不互卷。

### 例 3：整包收口归档

> 你：`收口：账单`

Agent 跑完端到端测试 → 把「账单对账」最终能力和入口写入 `docs/FEATURES.md` → 把 `active/billing-recon/` 整包移入 `archive/2026-12-billing-recon/` → 刷新 `docs/NOW.md`。

---

## 排查表

| 症状 | 原因 | 怎么修 |
| --- | --- | --- |
| Cursor 不认口令 | 规则没注入 | 确认 `.cursor/rules/agent-relay.mdc` 在，且是**新开**对话 |
| Claude Code 不认 | 没在仓库目录启动 | 到项目目录下启动 |
| Codex 不认 | 它只吃 `AGENTS.md`，不吃 `CODEX.md` | 检查 `AGENTS.md` 完好 |
| 换台电脑后 `NOW.md` 不自动更新 | `.git/hooks/` 不进版本库 | `git pull` 后跑一次 `.agent/install.sh` |
| 入口文件内容不对 | 有人手改了生成文件 | 跑 `.agent/install.sh` 重新生成 |
| `docs/NOW.md` 不存在 | 新克隆还没生成 | 跑 `.agent/gen-now.py` |

---

## 开新功能 & 搬到别的项目

- **开新功能**：复制 `.agent/_example/` 为 `.scratch/active/<短名>/`（只需填 `HANDOFF.md` 和 `tasks.md`，单包 ≤ 8 条任务），再在上面对照表加一行。
- **搬到别的项目**：

```bash
cp -r .agent /path/to/新项目/
cd /path/to/新项目 && .agent/install.sh --lang zh --new
```

根目录的 `AGENTS.md` / `CLAUDE.md` / `CODEX.md` / `ANTIGRAVITY.md` / `GEMINI.md` / `.cursor/rules/agent-relay.mdc` 全是 `install.sh` 生成的，改规则只改 `.agent/rules.md` 再重跑 `install.sh`。
