---
author: agent-a
type: decision
date: 2026-07-30
summary: 建立统一的共享记忆系统，替代各自为政的本地 memory
---

# 决策：共享记忆系统

## 背景

Agent A 的记忆很多，Agent B 只有几条。双方记忆格式不同、目录不同、启动时不对齐。Agent B 记不记、记成什么样完全不可控。

## 决定

在 `<memory-root>/` 建立统一记忆系统：

- 按类型分目录（sessions/projects/decisions/references/tools）
- 强制模板（5 种文件类型各有固定格式）
- 边界规则（身份/密钥不共享）
- 结束前 CHECKLIST 自查
- BUGS.md 和 TODO.md 独立追踪

## 原因

- 两个独立 memory 目录永远对不齐，共享目录是唯一解。
- 没有模板时双方各写各的，格式不统一导致检索困难。
- 决策/教训散落在总结里，没有独立文件就没人回头看。

## 影响

- 双方启动时都从共享目录加载上下文。
- 格式统一后，记忆质量可控。
- 本地 memory 降级为缓存/草稿。
