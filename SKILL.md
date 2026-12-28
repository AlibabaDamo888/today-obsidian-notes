---
name: obsidian-notes
description: "obsidian-notes：Obsidian 笔记格式三件套——Obsidian 风格 Markdown（wikilink、嵌入、callout、属性）、Bases 视图、JSON Canvas 白板。用户说「写个 Obsidian 笔记 / 用 wikilink 和 callout / 写 Bases 视图或白板」时用。不用于：普通 Markdown 文档、操作 Obsidian 界面。"
metadata:
  version: "today.1"
  today:
    category: notes
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Edit"
---

# obsidian-notes（Obsidian 笔记格式助手 · Today 改造版）

改自 obsidianmd/obsidian-skills（MIT，60,090★，2026-12-28）。3 个子技能各一份英文指南，先读 `skills/<name>/SKILL.md`。

## 何时用 / 何时不用

- **用**：写/改 Obsidian 风格笔记、Bases 视图、JSON Canvas 白板文件。
- **不用**：普通 Markdown 文档；操控 Obsidian 客户端。

## 路由

| 用户想做什么 | 读哪份 |
|---|---|
| wikilink、嵌入、callout、properties、tag | `skills/obsidian-markdown/SKILL.md`（含 CALLOUTS/EMBEDS/PROPERTIES 参考） |
| Bases 数据库视图（.base 文件） | `skills/obsidian-bases/SKILL.md`（+ FUNCTIONS_REFERENCE） |
| JSON Canvas 白板（.canvas） | `skills/json-canvas/SKILL.md`（+ EXAMPLES） |

## 纪律

- 语法严格按参考文件，别自创；不确定的语法先查 `references/`。
- 保留用户已有属性与链接，不擅自重命名。
