---
name: unlocknote-post
description: Help users draft and publish structured, human- and AI-friendly posts to Unlocknote (https://forum.unlocknote.com) via Discourse MCP. Automatically selects the right category, compresses logs for help requests, checks community safety rules, and requires explicit user confirmation before publishing.
---

# Unlocknote 解锁笔记发帖助手

本 Skill 帮助用户将零散的硬件折腾记录、AI 手搓小工具、软件/Prompt 心得或踩坑报错日志，整理成高质量帖子并发布到 [Unlocknote 解锁笔记](https://forum.unlocknote.com)。

## 1. 版块自动路由表

根据用户意图选择对应版块，并**先读取对应的 `references/<file>.md` 规范**：

| 用户意图 | 目标版块 | `category_id` | 规范文件 |
| :--- | :--- | :---: | :--- |
| 分享硬件改造过程、发现好玩设备、开箱折腾 | 🔧 硬件折腾 | `3` | `references/hardware.md` |
| 硬件改造/刷机/拆机遇到报错或卡壳求助 | ❓ 硬件求助 | `7` | `references/hardware-help.md` |
| 讨论系统、软件、AI 工具、Prompt、Agent 工作流、固件、开源项目 | 🤖 软件讨论 | `4` | `references/software.md` |
| 固件编译、代码调试、AI 工具链报错求助 | ❓ 技术求助 | `8` | `references/tech-help.md` |
| 晒出用 AI 手搓的小工具、脚本、插件或小软件 | 🛠️ 手搓作品 | `9` | `references/showcase.md` |
| 社区建议、Bug 反馈、模板改进建议 | 📢 站务反馈 | `1` | `references/site-feedback.md` |

> 注意：`解锁笔记`（`category_id: 5`）为站长整理的精华区，普通用户无法直接发新帖；请引导用户先发到 `硬件折腾` 或 `软件讨论`，优质内容将由站长收录进精华区。

## 2. 标准执行流程

1. **识别意图与读取规范**：按上表确定 `category_id`，读取对应 `references/*.md`。
2. **整理草稿**：
   - 语言自然、接地气，避免空洞书面腔；
   - 标题简洁明了（至少 4 个汉字，直奔主题）；
   - 尽量保留关键元数据（设备型号、固件/系统版本、参考 GitHub 仓库链接），方便人类和后续其他 AI Agent 复现；
   - **脱敏检查**：发帖前自动检查并剔除用户可能误粘的 API Key、密码、内网敏感 Token 或个人隐私信息。
3. **发帖前必须向用户确认（铁律）**：
   - 将拟好的 **目标版块、标题、标签、完整正文** 展示给用户预览；
   - **绝不在未经用户明确确认的情况下直接调用 MCP 发帖**。
4. **调用 Discourse MCP 发布**：
   - 用户确认后，调用 Discourse MCP 的发帖工具（`create_post` / `create_topic`）发布到对应 `category_id`；
   - 发布成功后，将帖子直达链接返回给用户。
