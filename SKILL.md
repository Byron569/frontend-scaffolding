---
name: frontend-scaffolding
description: Use before writing any frontend UI code on projects with 3+ pages. Triggers when the user asks to build a website or app frontend, create multiple pages, or let AI generate pages without an established skeleton. Enforces design tokens, tech stack, module boundaries, and a scaffold doc before implementation begins.
---

# Frontend Scaffolding / 前端骨架搭建

## Overview

**核心原则：前端骨架必须先于页面开发。** Before letting AI write any page, establish the skeleton — design style, tech stack, directory structure, module boundaries, component reuse rules, design tokens, and implementation plan. 项目越大越需要统一规范，否则页面越多越乱。

**What this skill builds:** A `frontend-scaffold.md` spec file that locks down every decision before a single component is written.

<HARD-GATE>
**Do NOT write any frontend code, create any component, scaffold any project, or generate any page** until the frontend-scaffold.md has been written AND the user has approved it. This applies to EVERY frontend project regardless of perceived simplicity. "Just a quick page" is how chaos starts.
</HARD-GATE>

## Right-Sizing: Prevent Over-Planning / 防止过度设计

The HARD-GATE enforces that a scaffold exists — it does NOT enforce that every step is fully fleshed out. Scaffolding depth must match project maturity. **设计 3 小时、代码 30 分钟就是失败。**

### Maturity tiers

| Tier | Project state | What MUST be locked | What can be deferred / best-effort |
|------|---------------|---------------------|------------------------------------|
| **T0 — Exploratory** | 产品方向未定、可能在 pivoting | Design tokens, tech stack, directory skeleton, AI rules file | Full API contracts (sketch only), module boundaries (only for pages that exist), full Git workflow |
| **T1 — Direction set** | 已知做什么、但细节在演进 | Above + API contracts for current entities, module boundaries for known modules, Git workflow | API contracts for future entities, performance budget, E2E tests |
| **T2 — Production** | 已上线或即将上线 | All 13 steps fully filled | — |

### Anti-over-design rules

- **不要为还不存在的模块先画边界。** 只为当前要做的页面定 module。
- **不要为没定的后端先写完整 API contract。** 先写当前已知实体的类型，未来实体标注 `// TODO: pending backend`。
- **目录结构只先建会用到的文件夹。** 不要预先建 20 个空目录。
- **每一步都可标 `deferred`。** 在 scaffold doc 里用 `[deferred — T2]` 标注延后项，明确何时补。
- **30 分钟原则：** 如果 scaffold 写超过 30 分钟还没进入实现，停下来问自己是不是在过度设计。

> 核心观点：骨架的目标是"让接下来的代码长在同一套规则上"，不是"把所有未来决策提前做完"。规则可以渐进，但不能没有。

## Anti-Pattern: "This Project Is Small Enough To Skip Scaffolding"

3 pages, 5 pages, 10 pages — all of them. A "simple" 2-page app without scaffolding still produces:
- Inconsistent button styles between pages
- Random font sizes (16px here, 18px there, 15px somewhere else)
- Duplicated components (same card re-implemented 4 times)
- No shared API layer
- Hardcoded colors everywhere

The scaffolding can be brief for small projects, but it MUST exist.

## The Wrong Way (Baseline Failure)

```
User: "Build me a SaaS dashboard with login, user management, orders, settings"
Agent (without this skill): "OK!" [starts building LoginPage.tsx]
→ 10 pages later: 5 different button styles, 3 different table implementations, no shared design tokens, API calls scattered everywhere
```

## Checklist

You MUST create a task for each of these items and complete them in order:

1. **Explore project context** — check existing codebase, read CLAUDE.md, understand what already exists
2. **Ask about backend situation** — Does the backend exist? What APIs are available? Data models defined?
3. **Design API contracts** — Define interfaces between frontend and backend (TypeScript types, API shapes)
4. **Define design tokens** — Colors, fonts, spacing, border-radius, shadows as unified variables
5. **Ask about design style** — Visual direction, reference sites, brand personality → reference existing frontend skills
6. **Choose tech stack** — Framework + UI component library, routing, state management
7. **Plan directory structure** — Pages, components, APIs, utils, styles — where everything lives
8. **Define module boundaries** — Which features are separate modules, what each module owns
9. **Set component reuse rules** — When to use UI lib components vs. when to build custom ones
10. **Style system & i18n prep** — Theme tokens, multi-language structure, CSS methodology
11. **AI tool rules file** — `CLAUDE.md` / `AGENTS.md` / `.cursor/rules`: code style, banned patterns, commit convention, test requirements
12. **Automation & quality gates** — ESLint, Prettier, Husky + lint-staged, Vitest, Playwright (scope per maturity tier)
13. **Git workflow** — branch strategy, commit granularity, PR/review rules
14. **Write scaffold doc** — Save to the project's existing docs convention; if none exists, default to `docs/specs/YYYY-MM-DD-frontend-scaffold.md`
15. **User reviews scaffold doc** — Ask user to review before proceeding
16. **Transition to implementation** — Invoke writing-plans skill to plan actual page building

## Process Flow

**Text summary (for environments that don't render dot):** Explore project context → check backend (if missing/unknown, ask about APIs & data models) → design API contracts → define design tokens → ask about design style → reference frontend skills (if available; otherwise fall back to structured Q&A) → choose tech stack → plan directory & module structure → set component reuse rules → write scaffold doc → user approves? (no → revise scaffold; yes → transition to implementation plan).

```dot
digraph scaffolding {
    rankdir=TB;
    "Explore project context" [shape=box];
    "Backend exists?" [shape=diamond];
    "Ask about backend\n(APIs, data models)" [shape=box];
    "Design API contracts\n(TypeScript types)" [shape=box];
    "Define design tokens\n(colors, fonts, spacing)" [shape=box];
    "Ask about design style\n(reference sites, vibe)" [shape=box];
    "Reference frontend\nskills for direction" [shape=box];
    "Choose tech stack\n(framework + UI lib)" [shape=box];
    "Plan directory &\nmodule structure" [shape=box];
    "Set component\nreuse rules" [shape=box];
    "Write scaffold.md" [shape=doublecircle];
    "User approves?" [shape=diamond];
    "Invoke writing-plans\nfor implementation" [shape=doublecircle];

    "Explore project context" -> "Backend exists?";
    "Backend exists?" -> "Ask about backend\n(APIs, data models)" [label="no / unknown"];
    "Backend exists?" -> "Design API contracts\n(TypeScript types)" [label="yes"];
    "Ask about backend\n(APIs, data models)" -> "Design API contracts\n(TypeScript types)";
    "Design API contracts\n(TypeScript types)" -> "Define design tokens\n(colors, fonts, spacing)";
    "Define design tokens\n(colors, fonts, spacing)" -> "Ask about design style\n(reference sites, vibe)";
    "Ask about design style\n(reference sites, vibe)" -> "Reference frontend\nskills for direction";
    "Reference frontend\nskills for direction" -> "Choose tech stack\n(framework + UI lib)";
    "Choose tech stack\n(framework + UI lib)" -> "Plan directory &\nmodule structure";
    "Plan directory &\nmodule structure" -> "Set component\nreuse rules";
    "Set component\nreuse rules" -> "Write scaffold.md";
    "Write scaffold.md" -> "User approves?";
    "User approves?" -> "Write scaffold.md" [label="no, revise"];
    "User approves?" -> "Invoke writing-plans\nfor implementation" [label="yes"];
}
```

**The terminal state is the implementation plan.** Preferred path: invoke `writing-plans` if available. Fallback: produce the phased plan inline. Do NOT invoke any implementation skill directly.

## The Process

### 1. Explore Project Context

Check what already exists:
- Read `CLAUDE.md` or `AGENTS.md` for project conventions
- Check if there's an existing frontend project (package.json, existing components)
- Understand if this is greenfield or adding to an existing app
- Check for existing API documentation or backend code

### 2. Backend Situation / 后端情况

**Ask before anything else about the UI.** The backend defines your data shapes. Without knowing what data flows in, you cannot design meaningful interfaces.

Ask one question at a time:
- "Does the backend already exist? If so, what APIs are available?"
- "What data models / entities does the system have? (User, Order, Product, etc.)"
- "Is there an API documentation (Swagger/OpenAPI) or database schema I can reference?"

**If the backend is not yet decided:** Do NOT block forever. Capture what is known (current entities, planned shape), mark unknowns as `// TODO: pending backend`, and move on. For T0 exploratory projects, a mock data shape is enough to start. Key point: 不要让"后端没定"变成无限期卡点——已知部分先定，未知部分标注延后。

Key point: 如果后端还没确定，先记录当前已知的数据模型和接口契约意图，标注未知项，再继续。

### 3. API Contracts / 接口契约

Before any UI work, lock down the data contracts **for entities the current sprint actually needs**:

- Define TypeScript types/interfaces for currently-known entities and their API responses
- Document API endpoint shapes (request/response) for endpoints the UI will call in Phase 1
- Establish a shared API client layer pattern (where API calls live, how errors are handled)

**Scope rule:** Only define types for entities you will actually render. Unknown/future entities → `// TODO: pending backend` placeholder. Do NOT write a complete OpenAPI spec for a product direction that may pivot.

Example output:
```typescript
// types/user.ts
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
  createdAt: string;
}

// api/user.ts
// GET /api/users/:id → User
// POST /api/users → User
// PUT /api/users/:id → User
// DELETE /api/users/:id → { success: boolean }
```

> 关键观点：接口契约是前后端协作的基础。API shape 和 TypeScript 类型必须先定好，前端才能知道每个页面要展示什么数据、调什么接口。

### 4. Design Tokens / 设计 Token

**Define tokens BEFORE asking about design style.** This ensures the style conversation is grounded in concrete constraints.

Define as unified variables (CSS custom properties, Tailwind config, or token file):

| Category | Token Examples |
|----------|---------------|
| **Colors** | `--color-primary`, `--color-bg`, `--color-text`, `--color-border`, `--color-error` |
| **Typography** | `--font-sans`, `--font-mono`, `--text-xs` to `--text-3xl`, `--leading-tight` to `--leading-loose` |
| **Spacing** | `--space-1` (4px) to `--space-16` (64px), consistent scale |
| **Border Radius** | `--radius-sm` (4px), `--radius-md` (8px), `--radius-lg` (16px) |
| **Shadows** | `--shadow-sm`, `--shadow-md`, `--shadow-lg` |

> **Hard rule:** 所有颜色、字号、间距、圆角、阴影，都必须从设计 Token 里取，不允许在任何组件里硬编码 `16px`、`#3B82F6`、`0.5rem` 这种值。

### 5. Design Style / 设计风格

Now ask about visual direction. The user's article provides a framework. Ask one question at a time:

**Sample questions:**
- "What's the product type? 官网 / 后台管理 / SaaS 工具 / 内容社区 / App 页面？"
- "Any reference sites or apps whose visual style you like? Send URLs or screenshots."
- "What's the vibe? 简洁 / 商务 / 科技感 / 年轻化 / 工具化 / 内容型？"

**Reference existing frontend design skills if available.** The table below lists skills that may help guide visual direction. These are **soft references** — use them only if the skill is actually registered in the current environment (verify via the Skill tool discovery mechanism before invoking).

| Skill | When to Reference |
|-------|------------------|
| `design-taste-frontend` | 通用前端设计方向，landing page、portfolio、redesign 场景 |
| `imagegen-frontend-web` | 需要生成设计参考图时，按 section 逐个生成 |
| `high-end-visual-design` | 高端 agency 级视觉，追求 $150k+ 设计品质 |
| `minimalist-ui` | 极简 editorial 风格，暖色单色调、bento grid |
| `industrial-brutalist-ui` | 工业 brutalist 风格，军工/终端/数据密集型界面 |
| `redesign-existing-projects` | 已有项目需要视觉升级，先 audit 再改 |
| `image-to-code` | 已有设计图需要转为代码 |
| `brandkit` | 需要品牌视觉系统（logo、配色、typography board） |

**How to reference (if available):** When the design conversation reaches the right point, say:
> "Let me load the [skill-name] skill to help us define the visual direction."

Then load the skill and apply its framework. Do NOT just list skills — actively use the most relevant one.

**Fallback if a referenced skill is NOT registered:** Do not block. Fall back to the design tokens and style questions defined in Step 4 and Step 5 of this skill. The visual direction can still be locked down through structured Q&A with the user (reference sites, product type, vibe, brand colors). The scaffold doc is the deliverable — the design skill is a bonus, not a requirement.

> 关键观点：不是让你抄 UI。参考是为了确定方向，成熟的视觉节奏、留白方式、组件组织方式可以学习，但不能直接复制风格。

### 6. Tech Stack / 技术方案

With tokens and style defined, choose the technology foundation:

**Framework (管项目结构):**
| Option | Best For |
|--------|----------|
| React (Vite / CRA) | SPA, high interactivity, large ecosystem |
| Vue 3 (Vite) | 中小项目, 渐进式框架 |
| Next.js | SSR/SSG, SEO required, full-stack |
| Nuxt 3 | Vue SSR, SEO required |
| Taro / Uni-app | 小程序 / 跨端 |

**UI Component Library (管界面统一):**
| Library | Framework | Best For |
|---------|-----------|----------|
| Ant Design | React | 企业级后台, 功能强大, 组件齐全 |
| Element Plus | Vue 3 | Vue 后台系统 |
| Naive UI | Vue 3 | 轻量现代, 快速开发 |
| ShadCN UI | React/Vue | Tailwind-based, 灵活度高, 组件代码可控 |
| MUI | React | Material Design, SaaS 产品 |
| Vant | Vue | 移动端 H5 |
| Radix UI | React | 无样式组件, 自定义度高 |

> **硬性规则：** 成熟框架自带目录规范和最佳实践；成熟组件库已统一常用组件。**禁止绕开框架自己造轮子，禁止到处手写重复组件。**

### 7. Directory Structure / 目录结构

Define where things live **for the modules you are building now**. Below is the canonical full layout — only create the folders you will actually use in Phase 1:

```
src/
  pages/           # 页面组件，按模块分目录
  components/      # 可复用组件
    common/        #   通用组件 (Button, Input, Modal, Table)
    business/      #   业务组件 (UserCard, OrderTable)
  api/             # API 请求层
  hooks/           # 自定义 Hooks / Composables
  utils/           # 工具函数
  styles/          # 全局样式、设计 Token
  types/           # TypeScript 类型定义
  stores/          # 状态管理 (Pinia/Zustand/Redux)
  assets/          # 静态资源 (图片、图标)
  i18n/            # 多语言文件
```

> 关键观点：目录结构是 AI 写代码的地基。没有清晰的结构，AI 就会乱建文件夹、乱放文件。**但也不要预先建 20 个空目录** ——只建当前会用到的，未来模块到时候再加。

### 8. Module Boundaries / 模块边界

Group features into independent modules. **Only define modules for pages that actually exist or will exist in the next sprint** — do not pre-plan modules for hypothetical future features:

| Module | Owns | Pages |
|--------|------|-------|
| Auth | Login, Register, Password Reset | `/login`, `/register` |
| User | Profile, Settings, Team | `/user/*`, `/settings/*` |
| Order | List, Detail, Create | `/orders/*` |
| Content | Articles, Comments, Media | `/content/*` |

Each module:
- Has its own directory under `pages/` and `api/`
- Does NOT import directly from other modules' internals
- Shares types through `types/` and components through `components/business/`

> 关键观点：模块边界清晰 = 改一个功能时不会碰坏另一个功能。

### 9. Component Reuse Rules / 组件复用规则

**The 2-time rule:**
> 同类 UI 结构在项目里出现超过 2 次，必须抽象为可复用组件。禁止复制粘贴重复实现。

Priority order:
1. **Use UI component library** — Button, Input, Table, Modal, Menu, Card, Form, DatePicker, etc.
2. **Library not enough?** — Wrap library components into project business components
3. **Custom component** — Only when neither library nor wrapped component fits

**Mandate for agent constitution:**
> "同类 UI 结构出现超过 2 次时，必须优先抽象为可复用组件，不允许复制、粘贴、重复实现。"

### 10. Style System & i18n Prep / 样式系统与国际化

**Theme:**
- Define a single primary color → reserve theme extension mechanism
- 主题色不能散落在每个页面里手写，否则后面想换就要全项目改

**i18n preparation (even for single-language projects):**
- 所有用户可见文案统一管理（按钮、标题、提示、错误信息）
- 目录结构预留给多语言扩展
- 原因：中文两个字能放下，英文可能变一整句。不提前规划，切语言时按钮撑爆、标题换行、布局错位。

### 11. AI Tool Rules File / AI 工具规则文件

Modern AI-assisted development relies on persistent rule files that the coding agent reads on every session. **Skipping this means every new chat rediscovers conventions by accident.** Lock these in during scaffolding:

| File | Purpose | Min content |
|------|---------|-------------|
| `CLAUDE.md` | Project conventions for Claude Code / Trae | Stack summary, design tokens, banned patterns, test command, commit style |
| `AGENTS.md` | Generic agent rules (cross-tool) | Same minimal set — use when the team uses multiple AI tools |
| `.cursor/rules` | Cursor-specific rules (`.mdc` or `.md`) | Code style, forbidden imports, file placement rules |

**What every rules file MUST capture:**
- Tech stack & versions (so AI doesn't suggest deprecated APIs)
- Design token names (so AI doesn't hardcode `#3B82F6`)
- Banned patterns (e.g. "no inline styles", "no `any` in TS", "no `console.log` in prod")
- Test command (`pnpm test`, `pnpm test:e2e`)
- Commit convention (Conventional Commits / custom)
- Directory placement rules (where new pages/components/api files go)

**Maturity tiers:** T0 — single `CLAUDE.md` is enough. T1+ — split into `CLAUDE.md` + `.cursor/rules/*` per module.

### 12. Automation & Quality Gates / 自动化检查

Without automated checks, AI-generated code accumulates style drift, type errors, and broken tests regardless of how good the scaffold is. **Quality gates are what keep the skeleton rules actually enforced as the codebase grows.**

**Tiered setup — do not over-install for small projects:**

| Tool | T0 | T1 | T2 | Purpose |
|------|----|----|-----|---------|
| ESLint | ✓ | ✓ | ✓ | Lint rules, ban `any`, enforce import order |
| Prettier | ✓ | ✓ | ✓ | Code formatting |
| TypeScript strict | ✓ | ✓ | ✓ | `strict: true` in tsconfig |
| Husky + lint-staged | optional | ✓ | ✓ | Pre-commit hook runs lint+format on staged files |
| Vitest | optional | ✓ | ✓ | Unit/component tests |
| Playwright | — | optional | ✓ | E2E tests |
| CI (GitHub Actions / GitLab CI) | — | optional | ✓ | Run tests + lint on PR |

**Hard rules:**
- Pre-commit hook must run Prettier + ESLint on staged files (or the rules are decorative).
- `tsc --noEmit` must pass in CI.
- Test command must be a single line (`pnpm test`) — AI agents will run it.

> 关键观点：架构是规则，自动化是执行。没有自动化执行，规则在第三次 PR 时就会被忽略。

### 13. Git Workflow / Git 工作流

"Commit after skeleton" is necessary but not sufficient. Define the team's Git discipline in the scaffold so AI agents follow it consistently.

**Branch strategy (pick one — Trunk-based is the default for small teams):**
- **Trunk-based** (default): `main` + short-lived `feat/*` / `fix/*` branches. Simplest, fastest.
- **GitHub Flow**: `main` + feature branches + PR review. Good for teams.
- **Git Flow**: `main` + `develop` + feature/release/hotfix. Overkill for most AI-driven projects.

**Commit granularity:**
- One commit per logical change (NOT one commit per file, NOT one commit per sprint)
- Conventional Commits: `feat(auth): add login form`, `fix(order): correct price calc`, `chore: bump deps`
- AI agents SHOULD commit in small logical chunks, not giant "done everything" commits

**PR / review rules:**
- T0: direct commit to `main` is fine (solo / prototype)
- T1+: PR required, at least 1 reviewer
- T2: PR required, CI must pass, at least 1 reviewer, no direct push to `main`

**Branch protection (T1+):**
- `main` is protected — no force push, no direct push
- PR checks: lint, type-check, tests must pass before merge

### 14. Write Scaffold Doc

Save to: the project's existing docs convention (check `CLAUDE.md` / `AGENTS.md` / repo for an established specs folder). If none exists, default to `docs/specs/YYYY-MM-DD-frontend-scaffold.md`.

The scaffold doc MUST include all of these sections:

```markdown
# Frontend Scaffold: [Project Name]

## 1. Backend Context
- Backend status: [exists / being built / not started]
- Data models: [list key entities]
- API endpoints: [list key endpoints]

## 2. API Contracts
- TypeScript types defined for: [entities]
- API client pattern: [fetch wrapper / axios / react-query / etc.]

## 3. Design Tokens
- Colors: [primary, bg, text, border, error, success]
- Typography: [font family, scale]
- Spacing scale: [4px-based scale]
- Border radius: [sm, md, lg]
- Shadows: [sm, md, lg]

## 4. Design Style
- Product type: [官网 / 后台 / SaaS / 社区 / App]
- Visual direction: [简洁 / 商务 / 科技 / 年轻 / 工具 / 内容]
- Reference sites: [URLs]
- Design skill used: [which skill guided this]

## 5. Tech Stack
- Framework: [React / Vue / Next.js / etc.]
- UI Library: [Ant Design / Element Plus / ShadCN / etc.]
- State management: [Zustand / Pinia / Redux / etc.]
- CSS approach: [Tailwind / CSS Modules / styled-components / etc.]
- Routing: [React Router / Vue Router / Next.js file-based]

## 6. Directory Structure
[Full tree with explanations]

## 7. Module Boundaries
[Table: module → owns → pages]

## 8. Component Reuse Rules
- UI lib covers: [list component types]
- Business components to build: [list]
- Custom components needed: [list]

## 9. Style System
- Theme tokens: [how themes are managed]
- i18n structure: [locale files, key naming]

## 10. Cross-Cutting Concerns
- Accessibility (a11y): [baseline — semantic HTML, keyboard nav, focus visibility, color-contrast targets, alt text rule]
- Performance budget: [target LCP/CLS, initial JS budget, code-splitting strategy, image strategy]
- Testing strategy: [unit test framework, component test approach, whether Phase 1 sets up the test runner]
- Environment config: [API base URL per env, env variable file, build-mode separation]

## 11. AI Tool Rules File
- Rules file(s) to create: [CLAUDE.md / AGENTS.md / .cursor/rules]
- Captured conventions: [stack versions, design tokens, banned patterns, test command, commit style, directory placement]
- Maturity tier: [T0 single CLAUDE.md / T1+ split per module]

## 12. Automation & Quality Gates
- ESLint config: [ruleset, banned patterns]
- Prettier config: [shared config]
- TypeScript strict: [on/off]
- Husky + lint-staged: [yes/no — pre-commit runs]
- Test runner: [Vitest / Jest — and the single-line test command]
- E2E: [Playwright / none — deferred to T2 if not now]
- CI: [GitHub Actions / none — what it runs]

## 13. Git Workflow
- Branch strategy: [Trunk-based / GitHub Flow / Git Flow]
- Commit convention: [Conventional Commits / custom]
- PR rules: [direct to main / PR+review / PR+review+CI]
- Branch protection: [main protected, no force push — yes/no]

## 14. Implementation Scope (Phase 1 — Skeleton Only)
- [ ] Project initialized and runs
- [ ] Routing structure in place
- [ ] UI library integrated
- [ ] Design tokens defined
- [ ] Theme system wired up
- [ ] UI library coverage confirmed (which components are covered by the lib vs. need wrapping)
- [ ] Business wrapper components identified (only where UI lib is insufficient — do NOT rebuild lib components)
- [ ] App shell components: Layout, Nav, page frame (these are project-specific and expected to be built)
- [ ] API client configured (base URL, error handling, interceptors)
- [ ] Type definitions complete
- [ ] Home page renders with Layout shell
- [ ] i18n scaffold ready
- [ ] AI rules file created (CLAUDE.md / AGENTS.md / .cursor/rules) with stack, tokens, banned patterns, test command
- [ ] ESLint + Prettier configured and run via `pnpm lint` / `pnpm format`
- [ ] Husky + lint-staged pre-commit hook installed (T1+) — runs Prettier + ESLint on staged files
- [ ] Test runner (Vitest) configured and runs a smoke test via single `pnpm test` command
- [ ] Playwright E2E smoke test (T2 only — deferred otherwise)
- [ ] CI workflow (T2 only — deferred otherwise)
- [ ] Git workflow decided (branch strategy + commit convention documented)
- [ ] Initial skeleton committed (per Step 13 rules)

## 15. Out of Scope (Phase 1)
- [Full page implementations — these come after skeleton]
```

Do NOT include actual page content implementations. The skeleton phase is: **项目能跑起来，基础结构是对的。**

### 15. User Review Gate

> "Scaffold doc written and saved. Please review — especially the design style, tech stack, and module boundaries. Let me know if you want changes before we start the implementation plan."

Wait for user response. Revise if requested.

### 16. Transition to Implementation

- **Preferred:** Invoke the `writing-plans` skill to create the implementation plan, if it is registered in the current environment.
- The plan should start from the skeleton — NOT from scratch
- Phase 1: Skeleton setup (project init, tokens, layout, common components)
- Phase 2+: Per-module page building, one module at a time
- **Fallback if `writing-plans` is not available:** Continue inline — produce a phased implementation plan in the scaffold doc or a sibling file, following the same Phase 1 / Phase 2+ structure. Do NOT invoke any other skill.

## Quick Reference: Scaffold Checklist

| # | Item | Key Question |
|---|------|-------------|
| 1 | Backend | 后端好了吗？数据模型是什么？ |
| 2 | API Contracts | TypeScript 类型和 API shape 定了吗？ |
| 3 | Design Tokens | 颜色、字号、间距、圆角统一了吗？ |
| 4 | Design Style | 什么风格？有参考链接吗？ |
| 5 | Tech Stack | React or Vue? Ant Design or ShadCN? |
| 6 | Directory | 页面放哪？组件放哪？API 放哪？ |
| 7 | Modules | 登录、用户、订单、设置 — 边界清楚吗？ |
| 8 | Reuse Rules | >2次出现就封装成组件；UI 库已覆盖的不重建 |
| 9 | Style System | 主题怎么管？多语言预留了吗？ |
| 10 | Cross-Cutting | a11y / 性能预算 / 测试 / 环境变量 — baseline 定了吗？ |
| 11 | AI Rules File | CLAUDE.md / AGENTS.md / .cursor/rules 写了吗？ |
| 12 | Automation | ESLint / Prettier / Husky / Vitest 装了吗？pre-commit 跑吗？ |
| 13 | Git Workflow | 分支策略 / commit 规范 / PR 规则定了吗？ |
| 14 | Right-Sizing | 当前是 T0/T1/T2？只锁定该 tier 必须项，其余 deferred |
| 15 | Scope | 第一阶段只做骨架，不做具体页面 |

## Key Principles

- **Backend first, then UI** — 后端没定，别画页面；但后端未知项标 `// TODO: pending backend` 后即可继续，不要无限期卡点
- **Tokens before style** — 设计 Token 定了，再讨论视觉方向
- **One question at a time** — 不要一次性轰炸多个问题
- **Reference existing skills when available** — 别自己发明设计方法论；若引用的 skill 不存在，回退到本 skill 自带的问答流程
- **Skeleton before pages** — 骨架阶段的目标不是做多少页面，而是让后面的页面都长在同一套规则上
- **Right-size the scaffold** — 骨架深度必须匹配项目成熟度（T0/T1/T2）；设计 3 小时代码 30 分钟就是失败
- **Automate the rules** — 规则不进 pre-commit / CI 就是装饰品；ESLint + Prettier + Husky 是最低门槛
- **Persist conventions for AI** — 每次新对话都靠 AI 自己猜约定就是失败；写进 CLAUDE.md / AGENTS.md / .cursor/rules
- **Git discipline from day one** — 骨架一跑通就 commit；之后每个模块一个 feature 分支，PR review，禁止直推 main（T1+）
- **YAGNI** — 第一阶段只做必要的东西，不提前过度设计；只定义当前会做的模块，只建会用到的目录

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| 跳过骨架直接写页面 | <HARD-GATE> enforces this — cannot proceed |
| 没有后端信息就设计前端 | Step 2 — 已知部分先定，未知部分标 `// TODO: pending backend`，不无限期卡点 |
| 每个页面手写颜色/字号 | Step 4 design tokens enforced |
| 到处复制粘贴相同组件 | Step 9 2-time rule |
| 所有页面风格不一致 | Steps 4+5 lock style before coding |
| 模块互相随意引用 | Step 8 module boundaries |
| 中英文切语言后布局崩 | Step 10 i18n prep |
| 想换主色调要改几百个文件 | Steps 4+10 theme token system |
| 不读已有设计 skill 自己瞎写 | Step 5 enforces skill reference |
| 一次性写完所有页面 | Step 14 limits Phase 1 to skeleton only |
| 为不存在的模块先画边界 | Right-Sizing: 只为当前 sprint 的页面定 module |
| 为没定的后端写完整 OpenAPI | Step 3 scope rule — 只定当前实体的类型 |
| 预先建 20 个空目录 | Step 7 — 只建当前会用到的文件夹 |
| 设计 3 小时 / 代码 30 分钟 | Right-Sizing 30 分钟原则 — 超时停下来检查是否过度设计 |
| 每次新对话 AI 都重新猜约定 | Step 11 — 写 CLAUDE.md / AGENTS.md / .cursor/rules |
| 规则只在文档里没人执行 | Step 12 — ESLint + Prettier + Husky pre-commit hook 强制执行 |
| 骨架跑通后直接堆功能不 commit | Step 13 — 骨架先 commit，之后每个模块走 feature 分支 + PR |

## Real-World Impact

Without this skill, a 20-page project typically has:
- 5-8 different button styles
- 4+ different table implementations
- Hardcoded colors in 60%+ of components
- No shared API error handling
- 3x more time spent fixing inconsistencies than building features

With this skill, all pages share one skeleton → consistent, maintainable, AI-friendly codebase.

## Red Flags — STOP and Start Over

- Writing a page component before the scaffold doc exists
- Skipping backend questions because "we'll figure it out later"
- Hardcoding any color, font size, or spacing value
- Building the same UI element twice without extracting a component
- "This project is too small to need scaffolding"
- "I'll just do the design as I go"
- "The user didn't mention scaffolding so I'll skip it"
- Spending >30 minutes on scaffold for a T0 exploratory project
- Pre-defining modules / API contracts for features that don't exist yet
- Writing UI code without a CLAUDE.md / AGENTS.md / .cursor/rules file in place
- Skipping Husky/lint-staged setup on a T1+ project because "we'll add it later"
- Pushing directly to `main` on a T1+ project without a PR

**All of these mean: Stop. Follow the checklist from step 1.**
