# tiny-memory

> Portable, git-tracked project memory in plain Markdown — switch seamlessly across Cursor, Claude Code, Codex, and any other coding agent without relying on chat history.

一套极简、零依赖、跟着 Git 仓库走的 Agent 项目记忆 Skill。让你在 **Cursor、Claude Code、Codex** 等不同编码工具之间自由切换开发，新工具一打开仓库就知道项目约束、架构决策和干活边界，不再受限于某个聊天窗口的上下文。

## Why tiny-memory?

- **Tool-agnostic（工具无关）**：纯 Markdown 入 Git，不绑定 `.cursor/`、`.claude/` 或任何云端账号/向量数据库。
- **Bounded（严格有界）**：`AGENTS.md` ≤ 100 行，`.agent/MEMORY.md` ≤ 120 行 / 3 KB，防止上下文膨胀与记忆腐烂。
- **Progressive disclosure（渐进式披露）**：启动只读精简入口与长期记忆，流水账按月存放在 `.agent/journal/`，默认不读、按需 `rg` 检索。
- **Repo-first（仓库优先）**：不复述代码树和 `git log` 已有信息，只记代码里看不出的 **Why、红线、被否决方案、外部约束与文档指针**。

## Directory Structure

在任意仓库初始化后，会生成以下结构：

```text
repo-root/
├── AGENTS.md                 # 自动加载入口（≤100行）：命令、硬规则、文档指针
├── CLAUDE.md -> AGENTS.md    # 软链，兼容 Claude Code
└── .agent/
    ├── MEMORY.md             # 有界长期记忆（≤120行 / 3KB），启动必读，随时修剪
    ├── ROLE.md               # 可选（≤50行）：多 Agent 协作时的角色与派工边界
    └── journal/
        └── YYYY-MM.md        # 只追加的高信号流水账，启动不读，按需检索
```

## Install

使用 [skills.sh](https://skills.sh/) CLI 一键安装：

```bash
npx skills add 0punchman/tiny-memory
```

或手动复制 `skills/tiny-memory/` 到你的 Agent Skills 目录（如 `~/.agents/skills/tiny-memory/` 或 Cursor User Agent Store）。

## Usage

- **初始化仓库记忆**：在任意项目中对 Agent 说「用 `tiny-memory` 初始化这个项目的记忆」或直接输入 `/tiny-memory`。
- **记录长期决策/纠偏**：对话中直接说「把这个决定记到项目记忆里」，Agent 会自动过三关（仓库优先 / 持久化 / 预防踩坑）并路由到对应文件，同时顺手修剪过期条目。
- **记录阶段里程碑**：让 Agent 追加到 `.agent/journal/YYYY-MM.md`，不污染启动上下文。

## License

MIT
