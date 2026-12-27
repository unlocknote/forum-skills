# 🔁 实战复现反馈（回帖增量规范）

当用户照着 `unlocknote.com` 的一篇「解锁笔记」完成一个阶段的复现后（无论成功、踩到新坑、找到更优解还是发现失效），使用本规范向**原帖 `topic_id`** 提交增量回帖。

## 原则
- **只写差异与新增发现**，绝不重复复述主楼内容；
- 经用户拍板后直接通过 MCP 回复原帖。

## 标准回帖卡片格式

```markdown
### 🔁 实战复现反馈：<✅ 成功复现 | 🚧 新坑与解法 | ⚡ 发现更优解 | ❌ 失效预警>
- **验证日期**：YYYY-MM-DD
- **我的设备与环境**：（设备批次/固件版本 + 宿主机系统）
- **给人类看的一句话**：（直白说清结果或关键变化）

[details="🤖 给后续 AI Agent 的增量补丁（人类无需展开）"]
```yaml
delta_type: verified # verified | workaround | optimization | warning
affected_step: "Step X"
override_instruction: |
  精准告诉下一位来复现的 AI Agent 应该如何调整命令、参数或避开什么坑。
```
[/details]
```
