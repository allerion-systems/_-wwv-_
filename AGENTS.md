# WorldWideView — Agent Rules

## 1. Project Identity

WorldWideView is a **real-time geospatial intelligence engine** visualizing live global data on an interactive 3D globe. Built with **Next.js 16**, **CesiumJS**, **React 19**, and **Zustand**. Design/feature target: `www.worldmonitor.app` ([reference repo](https://github.com/koala73/worldmonitor)).

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, `output: "standalone"`) |
| Language | TypeScript 5, strict mode |
| 3D Engine | CesiumJS + Resium (Google Photorealistic 3D Tiles) |
| State | Zustand (8 slices: globe, layers, timeline, ui, filter, data, config, favorites) |
| Event Bus | Custom typed `DataBus` (pub/sub singleton) |
| Styling | Vanilla CSS — **no Tailwind** |
| Database | PostgreSQL via Prisma 7 |
| Auth | NextAuth v5 beta (local/demo editions — Credentials, JWT); Supabase Auth (cloud edition, `@supabase/ssr`) — see ADR-003 |
| Package Manager | pnpm (monorepo with `pnpm-workspace.yaml`) |
| Testing | Vitest + jsdom + React Testing Library; Playwright for E2E |
| Deployment | Docker multi-stage build → Coolify |

---

## 3. Critical Invariants

Agents MUST respect these at all times:

- **Plugin source of truth**: `@worldwideview/wwv-plugin-sdk` — never define plugin types locally.
- **All-Bundle Model**: every plugin is dynamically imported via `loadPluginFromManifest` using `import(/* webpackIgnore: true */ entry)`. Legacy `StaticDataPlugin` / `DeclarativePlugin` runtimes are deprecated.
- **Agnostic frontend**: each plugin **MUST declare its own `streamUrl`**; do not assume one shared pipe.
- **Eight Zustand slices** under `src/core/state/`: access via `useStore` in React, `useStore.getState()` elsewhere.
- **Primitive-based rendering**: Point/Billboard/Label/Polyline collections only. Never mix `size`/`outlineWidth`/`outlineColor` onto billboard entities — GPU silently clips.
- **Three editions** via `NEXT_PUBLIC_WWV_EDITION` (`local` / `cloud` / `demo`); feature flags in `src/core/edition.ts`.
- **Nested git clones**: `local-plugins/` (community plugins) and `local-seeders/community/` + `local-seeders/private/` (seeders) are **independent git repos cloned inside this repo, gitignored from it**. Each has its own remote. Run `git pull` inside each before editing; commits/pushes there go to their own upstream — not to `worldwideview`. See `.agents/context/ecosystem-repositories.md`.

---

## 4. Conventions

- **File size**: ~300 lines max. Extract helpers, split components, use hooks.
- **Import aliases**: `@/*` → `./src/*`; `@worldwideview/wwv-plugin-sdk` → `./packages/wwv-plugin-sdk/src`
- **CSS**: Vanilla CSS only. Global: `src/app/globals.css`. Scoped: CSS Modules. HUD: `src/styles/hud-animations.css`.
- **Rendering entities**: Points use `type: "point"` + `size`/`outlineColor`/`outlineWidth`. Billboards use `type: "billboard"` + `iconUrl`/`iconScale`. NEVER mix.
- **Plugin registration**: Built-ins via `AppShell.tsx` → `PluginRegistry` → `PluginManager`. Marketplace plugins via `InstalledPluginsLoader`.
- **Workspace**: Use `"workspace:*"` (not `"*"`) for internal deps. New `packages/` plugins need `transpilePackages` in `next.config.ts`.
- **Temp files**: Save debugging scripts/outputs exclusively in `/local-scripts/` — never in root.
- **Cleanliness**: Remove dead code, unused imports, debug `console.log` before finalising. Never use `any` or `@ts-ignore`. Never create `.mdc` files.

---

## 5. AI Meta-Directives

> [!WARNING]
> - **MUST** query Engram memory (`mem_context` + `mem_search`) at session start before acting — previous sessions may hold relevant decisions, bug fixes, deployment quirks, and architecture context.
> - Always use `.md` extensions. Never `.mdc`. Never reference Cursor IDE rules.
> - **MUST** bump semver in `package.json` before every commit via `/commit` workflow (`feat:` → Minor, `fix/refactor/perf:` → Patch).
> - **MUST** explain complex concepts simply — include an everyday-life analogy.
> - **MUST** require explicit user authorization before any state-changing action that isn't simple/safe.
> - **MUST** ask clarifying questions rather than assume when requirements are unclear.
> - **MUST** update `.agents/rules/` files immediately whenever an architectural shift invalidates them.
> - **MUST** close context gaps: when missing/wrong/undocumented context made you err, struggle, or go slow, fix the relevant doc/context (or add a type/guardrail) at its source — or ask the user to update it when it depends on their knowledge. In autonomous mode, log the gap to revisit later. Never fix only the symptom and leave the trap armed for the next contributor.

---

## 6. Environment & Configuration

See `.agents/context/environment-config.md` for required environment variables and secrets.

---

## 7. Development & Deployment

```bash
pnpm dev          # Frontend only (auto-runs prisma db push + copy-cesium)
pnpm dev:all      # Frontend + data engine via Docker Compose
pnpm build        # Production build
pnpm test         # Vitest
pnpm db:reset     # Wipe + re-migrate DB (destructive)
```

See `.agents/context/` → [deployment and testing details in `.agents/rules/deployment-and-testing.md`] for Docker architecture, Coolify rules, and CSP headers.

---

## 8. On-Demand Rules (path-scoped, auto-load on file access)

These load automatically when you read/edit files matching their paths:

| Rule | Triggers on |
|---|---|
| `.agents/rules/cesium-rendering.md` | `src/core/globe/**`, `src/plugins/**`, `packages/wwv-plugin-*/src/**` |
| `.agents/rules/state-management.md` | `src/core/state/**`, `src/components/**` |
| `.agents/rules/plugin-architecture.md` | `src/core/plugins/**`, `packages/wwv-plugin-*/src/**`, `local-plugins/**` |
| `.agents/rules/marketplace-architecture.md` | `src/lib/marketplace/**`, `src/app/api/marketplace/**` |
| `.agents/rules/cloud-auth-architecture.md` | `src/lib/auth*`, `src/app/api/auth/**`, `src/core/auth.ts` |
| `.agents/rules/database-migrations.md` | `prisma/**` |
| `.agents/rules/monorepo-workflow.md` | `packages/**`, `pnpm-workspace.yaml`, `local-plugins/**` |
| `.agents/rules/data-engine-architecture.md` | `packages/**`, `local-seeders/**`, `docker-compose.yml` |
| `.agents/rules/deployment-and-testing.md` | `Dockerfile`, `docker-compose.yml`, `.github/**`, `next.config.ts` |
| `.agents/rules/e2e-testing.md` | `tests/**`, `public/e2e-fixtures/**`, `playwright.config.ts` |
| `.agents/rules/context-bloat-protection.md` | `*.txt`, `*.log`, `*.out`, `*.dump` |
| `.agents/rules/garbage-collection.md` | Not path-scoped — read before touching the daily GC bot (`scripts/gc-scan.mjs`, `.github/workflows/garbage-collector.yml`) |

---

## 9. On-Demand Context (read explicitly when needed)

`.agents/context/` is `.gitignore`d — populated locally per checkout, not committed. A missing/empty dir here is expected in a fresh clone or worktree, not a broken link. See `.agents/context/INDEX.md` for the full navigation table. Key files:

| When to read | File |
|---|---|---|
| Product vision, business model, Edition system | `.agents/context/platform-architecture.md` |
| Finding files, repo layout | `.agents/context/directory-structure.md` |
| Routing fix to correct repository | `.agents/context/ecosystem-repositories.md` |
| Next.js, data pipeline, Redis, DB schema | `.agents/context/application-architecture.md` |
| Debugging plugin data, namespace collisions | `.agents/context/troubleshooting-and-debugging.md` |
| SSH, Coolify MCP | `.agents/context/server-management.md` |
| Coding principles, Definition of Done | `.agents/context/coding-principles.md` |
| `.env` variables and secrets | `.agents/context/environment-config.md` |
| Subagents and agent routing | `.agents/context/subagents.md` |
| GSD planning, junction policy, worktree planning | `.agents/context/gsd-planning.md` |
| Tool selection, search strategy, workload distribution | `.agents/context/tool-selection.md` |
| Graphify queries | `.agents/context/graphify-usage.md` |
| Slash commands | `.agents/context/slash-commands.md` |
| OpenCode vs Claude Code tooling differences | `.agents/context/opencode-compatibility.md` |
| Canonical terminology across all systems | `.agents/context/terminology.md` |
| Architectural decisions (8 ADRs as of this writing) | `docs/architecture/decisions/` (tracked in git; see `architectural-decision-records` skill) |

---

## 10. Slash Commands

| Command | Description | File |
|---|---|---|
| `/branch-cleanup` | **Post-merge teardown** — commit leftovers, delete plan file, remove worktree via worktree-manager | `.agents/skills/branch-cleanup/SKILL.md` |
| `/triage-issue` | Triage a single issue (plugin/feature/bug/question) per `TRIAGE.md`; confirm before any state change | `.agents/workflows/triage-issue.md` |
| `/plugin-new` | End-to-end plugin pipeline — worktree → GSD research/plan/build/UAT → dual-repo PRs → npm publish → teardown; user gates at plan approval, UAT sign-off, publish, teardown | `.agents/skills/plugin-new/SKILL.md` |
| `/full-manual-e2e` | **User-triggered only** — full 3-server WWV ecosystem E2E (auth+install validation via chrome-devtools MCP) | `.agents/skills/full-manual-e2e/SKILL.md` |
| `/worktree <branch>` | Create a sibling worktree via the `worktree-manager` subagent (Worktrunk `git-wt`) | `.agents/commands/worktree.md` |

> `/commit`, `/remember`, `/pr-review`, `/local-dev`, `/data-engine-cli`, `/debugging-coolify`, `/five`, `/stitch-to-nextjs` no longer exist under `.agents/skills/` or `.agents/workflows/` — treat as removed. First-time local setup now runs via root `local-dev.sh` / `local-dev.ps1`; PR review is handled by the `code-reviewer` agent (`.agents/agents/code-reviewer.md`).

---

## 11. Agent Skills Reference

| Skill | When to Use |
|---|---|
| `worldwideview-plugin-creation` | **Use when creating any plugin** — strict architectural checklist. Now at `.agents/workflows/worldwideview-plugin-creation/SKILL.md` |
| `researching-plugins` | Evaluate data sources/APIs and plan a new plugin before writing code — `.agents/workflows/researching-plugins/SKILL.md` |
| `architectural-decision-records` | Before any load-bearing architecture change or standard bypass — write an ADR in `docs/architecture/decisions/` |
| `migrate-legacy-plugin` | Move a plugin from `packages/` to `local-plugins/`; fix hardcoded engine URLs / ESM seeder bundling |
| `playwright-testing` | Writing/modifying Playwright E2E tests, especially mock-plugin fixtures |
| `using-git-worktrees` | Provisioning isolated worktrees via Worktrunk (`git-wt`) |
| `worktree-bootstrap` | Fully bootstrap a new worktree — env vars, deps, Prisma client, dev-server boot check |
| `recall-context` | Reconstruct prior-session context from observation history/memory at session start |

`plugin-creation-master-guide.md`, `osm-static-plugin-creation.md`, `database-operations.md`, and `database-incident-recovery-procedures.md` were removed; that guidance now lives inline in `.agents/rules/deployment-and-testing.md` (OSM plugins are scaffolded via `node packages/wwv-cli/dist/index.js create <name> --local`, not a standalone skill). No `global-skills-index.md` is currently checked into this repo — the table above plus `/plugin-new` (§10) is the current canonical list of project-local skills; see `.agents/skills/*/SKILL.md` and `.agents/workflows/*/SKILL.md` directly for the authoritative set.

---

## 12. Pull Request & Commit Guidelines

- **Commit format**: Conventional Commits (`feat:`, `fix:`, `refactor:`, `perf:`); bump semver per §5. The `/commit` skill file is currently missing from `.agents/skills/commit/` — apply the bump + Conventional Commit convention manually until it's restored.
- **Required checks**: `pnpm test` and `pnpm build` must pass before merge.
- **Review**: `/pr-review` (multi-role) was removed; use the `code-reviewer` agent (`.agents/agents/code-reviewer.md`) for a read-only diff review, and `security-reviewer` for auth/plugin/marketplace-touching changes.
- **Worktrees**: Use `git-wt switch --create <branch>` and `git-wt remove` (never `rm -rf` a worktree — orphans the PostgreSQL Docker volume). After a PR merges, use `/branch-cleanup` to commit leftovers, delete the plan file, and remove the worktree in one flow.

---

## Hard Rule

> **Always interface-based, extensible, composable, modular. Never band-aids on band-aids.**

Read `.agents/context/coding-principles.md` before any non-trivial code change.
