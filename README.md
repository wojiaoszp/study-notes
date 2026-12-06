# study-notes — 学习笔记整理 Skill

> **思路先行，格式只是载体。**

一个适配**任意 AI 编程助手**的 skill（Claude Code / Cursor / Cline / Codex CLI 皆可，也可手动执行）：把**任意格式**的学习素材整理成**结构化学习笔记**，输出格式任意。

## 它能做什么

| 输入（任意格式） | 输出（任意格式） |
|---|---|
| Jupyter notebook（`.ipynb`，优先） | Markdown |
| Jupyter HTML 导出 | 单文件 HTML（自带全套 CSS/JS 设计系统） |
| Markdown / 纯文本 | docx / PDF（先出 md 再经 pandoc） |
| Word / PDF / 截图 / 代码文件 / 网页 / 对话内容 | … |

两种工作模式：

- **新建**：从零按模板骨架全量组织
- **更新**：源素材更新后，先通读已有笔记提取"原有思路"，然后**增量更新**——绝不全篇重写

## 核心思路：八原则

| # | 原则 | 一句话 |
|---|---|---|
| 1 | 概览表开篇 | 10 秒看清全貌 |
| 2 | 概念先讲，案例后综合 | 案例开头串概念章节号，形成回顾链 |
| 3 | 三列表格是主体 | `写法 \| 结果 \| 说明`，首行固定"原始数据" |
| 4 | 对比出真知 | 新概念必须和已学概念对比（loc vs iloc、arange vs linspace） |
| 5 | 大白话记法 | value_counts = "清点库存"，resample = "换把尺子量" |
| 6 | 坑显式标注 | ⚠ 注意块讲陷阱，源笔记错误"已修正" |
| 7 | 输出必须真实 | 每个输出实跑核对，没跑过的不许写 |
| 8 | 速查总表收尾 | 四列大表按类别汇总，复习时只看最后一章 |

## 安装与使用

`SKILL.md` 是标准 Agent Skills 格式（Markdown + frontmatter），**不绑定特定工具**：

- **Claude Code 等支持 skills 目录的助手**——克隆到 skills 目录即自动触发：
  ```powershell
  # Windows (PowerShell)
  git clone https://github.com/wojiaoszp/study-notes.git "$env:USERPROFILE\.claude\skills\study-notes"
  ```
  ```bash
  # macOS / Linux
  git clone https://github.com/wojiaoszp/study-notes.git ~/.claude/skills/study-notes
  ```
  以后想更新：`git -C ~/.claude/skills/study-notes pull`（Windows 把 `~` 换成 `$env:USERPROFILE`）
- **其他 AI 编程助手**（Cursor / Cline / Codex CLI 等）：把 [SKILL.md](SKILL.md) 的内容
  放进项目规则或系统提示，同样生效
- **不用 AI**：按下方「工作流」手动执行也完全可行

装好后对你的 AI 助手说这些话即可触发：

- "把 xx 整理成学习笔记"
- "按之前的思路更新笔记"
- "做成笔记 HTML"

## 工作流

```
阶段0 素材盘点 → 阶段1 提取思路 → 阶段2 内容提取与差异分析
→ 阶段3 验证与纠错 → 阶段4 组织成文 → 阶段5 校验交付
```

质量保障（skill 内置）：

- 代码类笔记的每个输出都**实跑核对**（含中文对齐逐字符保真、int32 这类细节）
- 源笔记错误**顺手修正**并注明"原笔记写的是 X……已修正"
- notebook 里没显示的输出（Jupyter 只显示单元格最后一个表达式）→ 补跑后进"补充"卡片
- 新增方法**三处同步**：概念章节、方法总览表、速查总表
- HTML 产物结构校验：标签配对 + 目录锚点核对
- 交付时汇报三件事：更新了什么、修正了什么、验证了什么

## 目录结构

```
study-notes/
├── SKILL.md                  # 工作流 + 方法论（六阶段 + 八原则）
└── references/
    ├── md-template.md        # Markdown 笔记模板
    └── html-template.html    # HTML 笔记模板（目录侧栏 + 代码卡 + 输出块 + ⚠/💡 组件）
```

HTML 模板组件一览：目录侧栏（滚动自动高亮当前章）、代码卡（五色语法高亮）、
输出块、补充卡（虚线框，放补跑的结果）、⚠ 注意 / 💡 说明块、示例三列表、速查总表。

## License

[MIT](LICENSE)
