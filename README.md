# today-obsidian-notes

```yaml
skill: obsidian-notes
repo: https://github.com/AlibabaDamo888/today-obsidian-notes
for: Today (todayai.cn) local skill
category: notes
what: "Obsidian 笔记格式助手（3 个子技能）：Obsidian 风格 Markdown（wikilink、嵌入、callout、属性）、Bases 数据库视图、JSON Canvas 白板。"
use_when:
  - "要写/改带 wikilink、callout、frontmatter、嵌入的 Obsidian 笔记"
  - "要写 Obsidian Bases 视图或 JSON Canvas 白板文件"
not_for:
  - "写普通 Markdown 文档（不要用）"
  - "操作 Obsidian 桌面软件界面"
triggers:
  - "帮我写个 Obsidian 笔记"
  - "这段改成 wikilink 加 callout"
  - "写一个 Obsidian Bases 视图"
skill_path: ~/.today/skills/user/obsidian-notes/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-obsidian-notes.git ~/.today/skills/user/obsidian-notes
commands:
  - "ls ~/.today/skills/user/obsidian-notes/skills/"
input: "笔记内容或要建的白板/视图需求"
output: "Obsidian 风格 Markdown / .base / .canvas 文件"
runtime: "纯文本指南；不联网"
upstream: https://github.com/obsidianmd/obsidian-skills
upstream_stars: "60,090"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)（2026-12-28：60,090 ★ · MIT）。上游 7 个子技能里取与「写笔记」最相关的 3 个，英文原文在 `skills/<name>/SKILL.md` + `references/`。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-obsidian-notes.git ~/.today/skills/user/obsidian-notes
```

## 实测（2026-12-28，Today Linux 沙箱）

- 纯 Markdown 指南，无脚本。

## 目录

```
├── SKILL.md
├── skills/obsidian-markdown/（SKILL + CALLOUTS/EMBEDS/PROPERTIES）
├── skills/obsidian-bases/（SKILL + FUNCTIONS_REFERENCE）
├── skills/json-canvas/（SKILL + EXAMPLES）
├── NOTICE.md
└── LICENSE
```

## 安全自检（skillspector v2.14.0 静态扫描 + 人工读源码）

- skillspector `--no-llm` 扫描：风险分 46（MEDIUM），命中 5 条（MEDIUM 4、HIGH 1）。**分数只是提示**。
- 人工结论：1 条 HIGH「analysis-evasion」是 SKILL 里「不确定的语法先查参考，不要自创」的措辞。纯 Markdown。
- 判定：可安装。文档中只写相对路径与公开链接，不含任何个人账号信息。

## 致谢

- 上游：[obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)

## 许可证

MIT，见 `LICENSE`。
