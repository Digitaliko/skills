# Bootstrap — Playbook

## Harness maturity model

Not every project needs a full harness on day 1. The harness grows with the project:

| Level | What you have | When |
|-------|--------------|------|
| **0 — None** | No CLAUDE.md, no rules, default linter | Before `/w-init` |
| **1 — Foundation** | CLAUDE.md, ai-implementation rules, strict linter | After `/w-init` |
| **2 — Workflow** | Full skill chain, REVIEW_RULES, CI quality gates | After first week |
| **3 — Feedback** | AI code review in CI, gen/eval separation, steering loop active | After ~10 PRs |
| **4 — Mature** | Rules derived from real data, high linter coverage, decreasing review comments | After ~50 PRs |

`/w-init` gets you to Level 1. The steering loop (`/w-harness` audits) moves you through levels 2-4.

## Start minimal, grow from data

The biggest mistake is over-engineering the harness on day 1:
- Writing 50 review rules before any PRs exist
- Adding complex architecture tests before the architecture is stable
- Creating elaborate workflow chains before understanding the project's rhythm

Instead:
1. Start with universal rules (the 10 in the template)
2. Let AI generate code and get reviewed
3. When a review comment appears twice → add to REVIEW_RULES.md
4. When a rule can be linted → add to linter config
5. Run `/w-harness` monthly to check coverage

**The harness that works is the one that grows from real problems, not imagined ones.**

## Stack detection

The bootstrap process auto-detects the stack to customize templates. Key signals:

| File | Stack | Linter | Test runner |
|------|-------|--------|-------------|
| `package.json` + `next.config.*` | Next.js | eslint | vitest/jest |
| `package.json` + `svelte.config.*` | SvelteKit | eslint | vitest |
| `package.json` + `vite.config.*` | Vite/React | eslint/biome | vitest |
| `Cargo.toml` | Rust | clippy | cargo test |
| `pyproject.toml` | Python | ruff | pytest |
| `go.mod` | Go | golangci-lint | go test |

Quality gate commands are derived from the detected stack:
- Node.js: `pnpm lint && pnpm type-check && pnpm test:run`
- Rust: `cargo clippy -- -D warnings && cargo test`
- Python: `ruff check . && mypy . && pytest`
- Go: `golangci-lint run && go test ./...`

## When the project already has harness files

If CLAUDE.md or rules already exist, `/w-init` should:
1. Read existing files to understand what's there
2. Identify gaps (missing REVIEW_RULES? No workflow skills?)
3. Offer to add missing pieces, not overwrite existing ones
4. Preserve any project-specific customizations
