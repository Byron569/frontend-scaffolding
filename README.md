# Frontend Scaffolding / 前端骨架搭建

> **"让 AI 写前端之前，先把骨架搭好，否则页面越多越乱。"**

A Claude Code / opencode skill that enforces frontend project scaffolding BEFORE any page implementation. Prevents the chaos of uncoordinated AI-generated pages by locking down design tokens, tech stack, module boundaries, and component reuse rules first.

## The Problem

Without scaffolding, AI-generated frontend projects with 10+ pages inevitably produce:
- 5-8 different button styles across pages
- Random font sizes (16px here, 18px there)
- Same components re-implemented multiple times
- No shared API layer
- Hardcoded colors everywhere
- **3x more time fixing inconsistencies than building features**

## What This Skill Does

Imposes a structured 13-step process (like brainstorming's design-first approach):

```
Backend → API Contracts → Design Tokens → Design Style → Tech Stack → 
Directory Structure → Module Boundaries → Reuse Rules → Scaffold Doc → Execute
```

**Hard gate:** No frontend code until the scaffold doc is written AND approved.

## Installation

```bash
# Copy to your Claude Code / opencode skills directory
cp -r frontend-scaffolding ~/.claude/skills/
# Or
cp -r frontend-scaffolding ~/.agents/skills/
```

Restart your session. The skill auto-registers.

## Usage

Just start building a frontend project. The skill triggers when you:

- Ask to build a website or app frontend
- Want to create multiple pages
- Start "vibe coding" a frontend without an established skeleton

The agent will guide you through scaffolding before writing any code.

## Skill Flow

| Step | Topic | Key Question |
|------|-------|-------------|
| 1 | Backend | 后端好了吗？数据模型是什么？ |
| 2 | API Contracts | TypeScript 类型和 API shape 定了吗？ |
| 3 | Design Tokens | 颜色、字号、间距统一了吗？ |
| 4 | Design Style | 什么风格？参考哪些站点？ |
| 5 | Tech Stack | React or Vue? Ant Design or ShadCN? |
| 6 | Directory | 页面放哪？组件放哪？API 放哪？ |
| 7 | Modules | 模块边界清楚吗？ |
| 8 | Reuse Rules | >2次出现就封装成组件 |
| 9 | Style System | 主题怎么管？i18n 预留了吗？ |
| 10 | Scope | 第一阶段只做骨架，输出 scaffold.md |

## Integrated Design Skills

During the design phase, this skill references existing frontend design skills:

| Skill | Use Case |
|-------|----------|
| `design-taste-frontend` | 通用设计方向 (landing, portfolio) |
| `imagegen-frontend-web` | 生成设计参考图 (per-section) |
| `high-end-visual-design` | 高端 agency 级视觉 |
| `minimalist-ui` | 极简 editorial 风格 |
| `industrial-brutalist-ui` | 工业/终端/数据密集型 |
| `redesign-existing-projects` | 已有项目视觉升级 |
| `image-to-code` | 设计图转代码 |
| `brandkit` | 品牌视觉系统 |

## Key Principles

- **Backend first, then UI** — API 没定，别画页面
- **Tokens before style** — Token 定了再讨论视觉
- **Skeleton before pages** — 骨架阶段不做具体页面
- **One question at a time** — 不轰炸多问题
- **Commit after skeleton** — 骨架跑通先 commit，再逐模块加功能

## Why "Scaffolding"?

This is based on the concept of **Vibe Coding Frontend Scaffolding (前端骨架)** — a methodology where you establish the skeleton (directory, modules, components, styles) before letting AI write any individual page. The skeleton ensures every page grows from the same ruleset, preventing the "every page looks like a different product" problem.

## Author

Created following the [Test-Driven Development for Skills](https://github.com/anomalyco/opencode) methodology (RED-GREEN-REFACTOR).

## License

MIT
