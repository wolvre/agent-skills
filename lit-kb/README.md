# lit-kb: Literature Knowledge Base Builder

An agent skill that turns a pile of literature (PDF / Office papers, reports, slides) into a searchable knowledge base.

**Pipeline**: batch text extraction → parallel close-reading by sub-agents into structured notes (single source of truth) → programmatic catalog & topic×type indexes → optional static web UI (bilingual CN/EN search, extractive summaries, online tag editing, delete-without-resurrect via `.kbignore`, LLM chat with dual-model battle).

> 中文说明见下方 [中文](#中文)。

## Package layout

```
lit-kb/
├── SKILL.md                        # Main skill file (workflow + engineering lessons)
├── README.md                       # This file
└── assets/
    ├── note-template.md            # Per-paper note template (YAML head + fixed sections)
    └── swarm-prompt-template.md    # Sub-agent close-reading prompt template
```

## Install

Copy the `lit-kb/` directory to a skills location:

- User scope: `~/.agents/skills/lit-kb/`
- Project scope: `<project>/.agents/skills/lit-kb/`

Or with the skills CLI: `npx skills add <owner>/agent-skills@lit-kb -g`

## Requirements

- Required: `pdftotext` (poppler), Python 3
- Office docs (optional): `antiword` for .doc; docx/pptx handled via Python's zipfile
- Web UI (optional): any modern browser; headless Chrome/Edge for end-to-end probes
- LLM features (optional): an OpenAI-compatible or Anthropic endpoint (Base URL + API key, stored only in the browser's localStorage)

## Usage

In any skill-capable agent, just ask naturally:

- "Build a knowledge base from the papers in `papers/`"
- "Index these PDFs and give me a searchable web interface"

The generated `knowledge-base/` ships its own maintenance commands (see the end of SKILL.md): incremental inventory, batch generation, catalog rebuild, validation, web data sync.

## Highlights

- Notes as the single source of truth: YAML metadata + fixed sections; every catalog/index/web dataset is generated, never hand-copied
- `.kbignore`: exclude dirs/files; web-side note deletion never touches originals and never resurrects on incremental rebuilds
- Battle-tested at scale: thousand-paper corpora, hundreds of parallel sub-agent batches (wave dispatch, quota-wall recovery, on-disk completion checks)
- Writable web UI: online tag editing, note deletion, all stats data-driven
- Verifiable at every phase: required sections, resolvable links, table rendering, Node unit tests, headless browser probes

---

## 中文

把一筐文献（PDF / Office 论文、报告、幻灯）变成可检索知识库的 Agent 技能：批量提取文本 → 子代理并行精读生成结构化笔记（唯一事实源）→ 程序生成目录与主题×类型索引 → 可选纯静态 Web 查询界面（中英文双语检索、摘要速览、标签在线增删改、`.kbignore` 删除防复活、LLM 对话与双模型 Battle）。

### 安装

- 用户级：`~/.agents/skills/lit-kb/`
- 项目级：`<项目>/.agents/skills/lit-kb/`
- 或用 skills CLI：`npx skills add <owner>/agent-skills@lit-kb -g`

### 依赖

- 必需：`pdftotext`（poppler）、Python 3
- Office 文档（可选）：`antiword`（.doc）；docx/pptx 用 Python 标准库 zipfile
- Web 界面（可选）：现代浏览器；端到端验证用无头 Chrome/Edge
- LLM 增强（可选）：OpenAI 兼容或 Anthropic 接口（配置仅存浏览器 localStorage）

### 使用

在支持技能的 Agent 环境中直接说人话触发，例如"把 `papers/` 目录做成文献知识库"、"给这些论文建个可查询的索引，带 Web 界面"。构建产物 `knowledge-base/` 自带维护命令（见 SKILL.md 末尾）。
