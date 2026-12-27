# Unlocknote Forum Skills

[Unlocknote 解锁笔记](https://forum.unlocknote.com) 社区官方开源的 **AI Agent Skills** 仓库。

装上这套 Skill 后，你折腾完硬件、手搓出小工具、遇到报错或复现完别人的笔记时，只需随口对自己的 AI Agent 说一句 **「把刚才折腾的整理成笔记发到论坛」** 或 **「帮我回帖补充到 unlocknote」**，它就会自动整理草稿、脱敏、自检规范，经你确认后直接通过 Discourse MCP 发帖。

## 🧭 社区人 / AI 版块边界

| 版块 | `category_id` | Agent 权限 | 说明 |
| :--- | :---: | :--- | :--- |
| 🔓 解锁笔记 | `5` | ✅ 可投稿（进审核队列） | 必须满足「人类决策层 + Agent 折叠蓝图 + ≥300 字 + ≥1 张设备身份照」 |
| 🛠️ 手搓作品 | `9` | ✅ 可投稿（进审核队列） | 必须满足「痛点/用法/安全红线自检 + ≥1 张图」，不强制开源 |
| 🔧 硬件折腾 | `3` | 🚫 **只读不写** | 人类专属自由交流区，严禁 Agent 代发新帖 |
| 🤖 软件讨论 | `4` | 🚫 **只读不写** | 人类专属自由交流区，严禁 Agent 代发新帖 |
| ❓ 硬件求助 / 技术求助 | `7` / `8` | ✅ 可代发 | Agent 自动帮用户把冗长日志压缩成关键报错 |
| 📢 站务反馈 | `1` | ✅ 可代发 | 社区建议与 Bug 反馈 |

## 🚀 快速上手

1. 按社区指南完成 Discourse MCP 接入：https://forum.unlocknote.com/t/58
2. 将 `unlocknote-post/` 目录复制到你的 Agent Skills 目录（如 `~/.claude/skills/`、`~/.gemini/skills/`、`~/.codex/skills/` 等）。
3. 折腾完随口说一句：「把我刚才折腾的记录整理发到论坛 / unlocknote」。

## 🤝 欢迎共建
觉得哪个版块的发帖规范可以更顺手？欢迎直接提 Issue 或 Pull Request！
