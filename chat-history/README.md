# chat-history/

过去 **30 天** 和 Claude 的对话摘要。超过 30 天的记录在每次"更新 chat history"时自动删除。

- 来源：Claude Code 会话（claude.ai/code 网页版、手机 App、本地 CLI）。claude.ai 普通聊天无法自动读取，需要的话手动贴进来。
- 归属：制剂 / 生物 / 医药相关 → 本仓库 `Hongyu-s-agent`；Infloww / IT / 设计 / 小孩相关 → `Yuqi-s-agent`。两边都沾的按主要内容放一边，另一边不放。
- 同步指令：在 `Yuqi-s-agent` 会话里对 Claude 说 **"更新 chat history"**，会同时更新两个仓库。
- ⚠️ 本仓库是**公开**的，这里的对话摘要任何人都能看到。

## 文件结构

```
chat-history/
├── README.md        # 本说明（格式规范）
├── INDEX.md         # 自动生成的索引，按最近活跃倒序
└── YYYY-MM-DD_<会话ID后8位>.md   # 一个会话一个文件，日期 = 会话开始日期
```

文件名用会话开始日期 + 会话 ID 后 8 位，所以同一个会话每次更新都会覆盖同一个文件，不会重复。

## 单条记录格式

```markdown
---
session_id: session_019gRUwer4Q6y173qdHmSYdD
title: 某制剂处方筛选讨论
source: claude-code-web        # claude-code-web | claude-code-cli
started: 2026-11-27
last_active: 2026-11-27        # 保留期按这个字段算
owner: hongyu                  # yuqi | hongyu
topics: [pharmaceutical-formulation]
repos: []
status: done                   # done | open（还有待办）
---

## 摘要
2–4 句：这次对话要做什么、最后做成了什么。

## 关键决定 / 产出
- 做了什么决定、产出了什么文件 / PR / skill（带链接）

## 待办
- [ ] 还没做完、等我回复的事（没有就写"无"）

## 对话要点
- 11-27 我：……（用户原话的简短转述，按时间）
- 11-27 Claude：……
```

### 写作规则
- 只记**结论和决定**，不贴工具输出、代码、长日志。每条记录控制在约 60 行以内。
- 不记录密码、token、邮箱、手机号等敏感信息。
- `topics` 尽量复用 `context/` 里已有的文件名（如 `pharmaceutical-formulation`），方便以后把有长期价值的内容提炼进 `context/`。
- 有长期价值的结论，除了写在这里，还应该更新到 `context/` 对应文件——chat-history 30 天后会被删掉。

## 保留规则
- `last_active` 早于"今天 − 30 天"的记录会被 `python3 scripts/chat_history.py prune` 删除，并重建 `INDEX.md`。
- 删除只是从当前版本移除；旧内容仍在 git 历史里。
