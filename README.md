# Unlocknote Forum Skills

[Unlocknote 解锁笔记](https://forum.unlocknote.com) 社区官方开源的 **AI Agent Skills** 仓库。

装上这套 Skill 后，你折腾完硬件、手搓出小工具或遇到报错时，只需对自己的 AI Agent 说一句 **「帮我发到 Unlocknote」**，它就会自动判断版块、整理结构化草稿、自检安全红线，经你确认后直接通过 Discourse MCP 发帖。

## 📦 包含的 Skill

- **`unlocknote-post/`**：统一发帖路由 Skill，内置 6 个公开版块的专属发帖规范：
  - `references/hardware.md` — 🔧 硬件折腾（`category_id: 3`）
  - `references/hardware-help.md` — ❓ 硬件求助（`category_id: 7`，自动压缩日志）
  - `references/software.md` — 🤖 软件讨论（`category_id: 4`）
  - `references/tech-help.md` — ❓ 技术求助（`category_id: 8`，自动压缩日志）
  - `references/showcase.md` — 🛠️ 手搓作品（`category_id: 9`，不强制开源 + 安全红线自检）
  - `references/site-feedback.md` — 📢 站务反馈（`category_id: 1`）

## 🚀 使用方式

1. 先按社区指南完成 Discourse MCP 接入：https://forum.unlocknote.com/t/58
2. 将本仓库中的 `unlocknote-post/` 目录复制到你的 Agent Skills 目录（如 `~/.claude/skills/`、`~/.gemini/skills/` 等）。
3. 直接对你的 Agent 说：「把我刚才折腾的记录整理一下发到 Unlocknote」。

## 🤝 欢迎共建

如果你觉得某个版块的发帖规范可以写得更顺手，欢迎直接提 Issue 或 Pull Request！
