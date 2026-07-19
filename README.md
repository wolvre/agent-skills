# agent-skills

A collection of agent skills. Each subdirectory is an independently installable skill.

## Skills

| Skill | Description |
|---|---|
| [lit-kb](lit-kb/) | 文献知识库构建与查询：把一筐文献（PDF/Office）变成可检索的知识库（笔记 + 目录索引 + 纯静态 Web 界面）。Literature knowledge-base builder: extraction → parallel close-reading notes → catalogs → static search UI. |

## Install

With the skills CLI, install a single skill from this repo:

```bash
npx skills add <owner>/agent-skills@lit-kb -g
```

Or copy the skill directory manually:

- User scope: `~/.agents/skills/<skill>/`
- Project scope: `<project>/.agents/skills/<skill>/`
