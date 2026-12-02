# Agent Relay（v2）

**六句口令 + 纯 Git，让 Claude Code、Codex、Cursor、Antigravity 在不同设备间无缝接力 —— 拉下代码就知道：干到哪了、做了什么功能、要怎么测。**

[English (v1) →](./README.md)

---

## 要解决什么

你同时用多个 AI 编程工具、甚至在多台电脑之间切换，但每次开新对话都是从零开始：

- Cursor 看不到 Claude 昨天干了什么
- 换台电脑后 Codex 不知道环境怎么跑、功能怎么测
- **最后是你在当人肉记忆体** —— 反复贴上下文、反复解释踩过的坑

更隐蔽的坑是**项目变大后的文档崩塌**：如果把一个大功能无限切出三四十张零散工单、交接文档不断追加、每张票都强制人工审计和完结，跑三个月就会堆出上百张僵尸票，一到收口问题集中引爆。

**聊天记录不是交接介质，克制的 Git 文件才是。**

---

## v2 核心架构：现状 / 活跃 / 归档三分离

借鉴 OpenSpec 的三分离思路，只管最核心的 **3+1 件事**：

1. **干到哪了** → `docs/NOW.md`（全局一页）+ `.scratch/active/<功能>/HANDOFF.md` + `tasks.md`
2. **上面做了什么功能** → `docs/FEATURES.md`（产品现状真相源，可按模块拆分子文件）
3. **要怎么测** → `docs/VERIFY.md`（仓库级启动与回归）+ 各包 `HANDOFF.md` 的 `## 怎么测`
4. **轻量复核** → 默认免审；需要另一个 Agent 把关时才喊 `复核`（只拦 P0/P1，最多 2 轮熔断）

```text
你的项目/
├── AGENTS.md / CLAUDE.md / CODEX.md / ANTIGRAVITY.md / GEMINI.md   ← 自动生成入口
├── .cursor/rules/agent-relay.mdc                                   ← 自动生成入口
├── .agent/                      ← 骨架（可移植，整个目录复制到新项目）
│   ├── rules.md                 ← Agent 行为唯一真相源
│   ├── 口令手册.md              ← 人看的一页：六条口令 + 活跃功能对照表
│   ├── 测试指南.md              ← 人工验收脚本
│   ├── install.sh               ← 生成入口 + 安装 pre-commit / post-commit 钩子
│   ├── gen-now.py               ← 生成 docs/NOW.md（兼容旧版 issues/*.md）
│   └── _example/                ← 新功能包样板（HANDOFF.md + tasks.md）
├── CONTEXT.md                   ← 领域名词表（极少变）
├── docs/
│   ├── NOW.md                   ← 【自动生成·覆盖式·≤500 tok】全局干到哪了（不入库）
│   ├── FEATURES.md              ← 【覆盖式】上面做了什么功能（产品现状）
│   └── VERIFY.md                ← 【覆盖式】怎么启动、有哪些坑、怎么跑回归
├── reference/                   ← 别人给的资料（账单、对方文档），不入库
└── .scratch/
    ├── active/                  ← 【只放正在干的】每包 ≤ 8 条任务，HANDOFF ≤ 60 行
    │   └── <功能短名>/
    │       ├── HANDOFF.md       ← 覆盖式交接卡：停在哪 / 下一步 / 怎么测 / 决策
    │       └── tasks.md         ← 单文件任务清单（[ ] / [~] / [x] / [!]）
    └── archive/                 ← 【收口后整包挪进来，Agent 默认不读】
        └── 2026-12-<功能短名>/
```

---

## 快速开始

```bash
git clone https://github.com/jiajia2888/agent-relay.git
cd /path/to/你的项目
/path/to/agent-relay/install.sh --lang zh --new
```

然后在**任意**工具开一个新对话，说一句 `干到哪了`。
换一台电脑时，只需 `git pull && .agent/install.sh`（重装本地 git hooks）即可接上。

---

## 六条核心口令（+ 一条可选）

| 你说 | 会发生什么 | 动哪些文件 |
| --- | --- | --- |
| **`接着干：×××`** | 翻译功能名 → 读 `HANDOFF.md` + `tasks.md` → 复述「停在哪 + 下一步 + 怎么测」再动手 | `tasks.md` + `HANDOFF.md` |
| **`干到哪了`** | 汇报全局或单个功能进度 | **纯只读** |
| **`有什么问题`** | 列出等你拍板的 `[!]` 项、阻塞项与健康提醒 | **纯只读** |
| **`复核：×××`**（可选） | 换另一个 Agent 轻量把关：只拦 P0/P1、最多 2 轮，结论覆写进 `HANDOFF.md` | `HANDOFF.md` |
| **`收口：×××`** | 跑整包端到端测试 → 把最终功能写入 `docs/FEATURES.md` → 整包归档进 `archive/` → 刷新 `NOW.md` | `FEATURES.md` + 归档目录 |
| **`提交`** / `收一下` | 列一眼全量改动（点名在途文件）→ 一次提交（`pre-commit` 自动拦密钥/大文件）→ `push` 单独问 | 只动 git |
| *`加流水`*（可选） | 仅喊这句时才往 `docs/里程碑流水.md` 末尾追加一条带署名的日记 | 只有流水文件 |

> **光说「接着干」不带功能名，必须念表反问并停住。** 绝不靠「上次在做 A」或「只剩一个包」瞎猜。

---

## 为什么 v2 能治住「大项目越用越乱」？

1. **用单文件 `tasks.md`（≤8 条）替代 45 个零散 `issues/*.md`** —— 任务超过 8~10 条就先 `收口` 归档再开 v2，消除无限切片带来的组合冲突。
2. **用覆盖式 `HANDOFF.md`（≤60 行）替代无限追加的 `map.md`** —— `gen-now.py` 超 100 行自动亮健康黄灯。
3. **把「怎么测」升级为一等公民** —— 仓库级 `docs/VERIFY.md` + 功能级 `HANDOFF.md` 的 `## 怎么测`，收口必须整包端到端实测通过。
4. **审计降级为轻量 `复核`** —— 默认免审；需要时只拦 P0/P1、2 轮熔断，避免两个 AI 互卷 10 轮烧 token。
5. **Fail-Closed 状态守卫 + 向下兼容** —— `gen-now.py` 遇到非法状态直接报错，不再静默吞票；同时**向下兼容**旧版 `.scratch/<功能>/issues/*.md`（把旧版 `ready-for-audit` 按包聚合现身，并修掉了 `Blocked by: none` 误报）。
6. **`pre-commit` 自动守卫** —— `install.sh` 自动装入 `pre-commit` 钩子，拦截 >5MB 大文件、私钥、API Key、`.env`、`node_modules`/`.venv`，所以日常 `提交` 可以放心一把梭，不再逼人做 A/B 分组选择题。

---

## 依赖

- `git`（必需：用于跨设备同步与 `pre-commit` / `post-commit` 钩子）
- `bash`
- `python3`（3.8+）

**零第三方包、不联网、不读聊天记录。**

## 许可

MIT，见 [LICENSE](./LICENSE)。
