# Implementation Protocol — Playbook

## Why search-first matters

The #1 most common AI code review comment across hundreds of PRs: **"This already exists."**

AI agents consistently create duplicates when equivalent functionality exists in the codebase. A 30-second search prevents a 30-minute review cycle. This is the single highest-ROI rule in any harness.

**Search checklist before creating anything:**
- Utility functions → search `lib/`, `utils/`, `helpers/`
- Hooks → search `hooks/`, `composables/`
- Components → search `components/`
- API patterns → search `server/`, `api/`, `routes/`
- Schemas/types → search `schemas/`, `types/`
- Constants → search `constants`, `config`

## The self-review protocol

Self-review catches mechanical violations (wrong imports, console.log, missing types). It does NOT catch semantic issues — that's what `/w-review` is for.

The self-review checklist comes from `REVIEW_RULES.md`. Each project defines its own rules derived from real PR review comments. Universal patterns:

| Category | Check |
|----------|-------|
| Types | No `any`, proper TypeScript |
| Imports | Using project path aliases, not deep relative |
| Logging | No `console.log` in production code |
| Config | No hardcoded URLs, keys, or IDs |
| Functions | Object arguments for 3+ parameters |
| Tests | Business logic has test coverage |

## Quality gates

Quality gates are **computational sensors** — fast, deterministic, run on every change. They catch what rules files can't:

1. **Lint** — import restrictions, code style, complexity
2. **Type check** — type safety, missing fields, wrong shapes
3. **Test** — regressions, business logic correctness
4. **Build** — full compilation, missing dependencies

**Max 3 self-fix rounds** is a circuit breaker. If the agent can't fix lint/type errors in 3 attempts, the issue is likely architectural — a human needs to decide.

## Common AI implementation mistakes

From analysis of real PR review data across multiple production projects:

1. **Creating duplicates** — utility/hook/component already exists (most common)
2. **Using `any` type** — disables type checking downstream
3. **Raw API calls instead of typed patterns** — bypasses type safety
4. **Wrong import paths** — using framework defaults instead of project wrappers
5. **Hardcoded values** — config belongs in env vars or constants
6. **Missing tests** for business logic with edge cases
7. **Scope creep** — "while we're here" refactoring that wasn't asked for

## Conventional commits

Commit messages describe intent, not implementation:
- `feat:` — new capability for users
- `fix:` — bug fix
- `refactor:` — code restructuring, no behavior change
- `chore:` — tooling, dependencies, CI
- `docs:` — documentation only
- `test:` — test additions or fixes
