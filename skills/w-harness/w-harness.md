Audit and improve the AI agent harness for the current project.

Accepts: `/w-harness` (full audit), `/w-harness <area>`, or `/w-harness init` to bootstrap a new harness.

Areas: `guides`, `sensors`, `context`, `constraints`, `feedback`, `evals`.

## Framework

Agent = Model + Harness. The harness is everything that isn't the model. When AI produces bad output, the fix is in the harness.

Two dimensions, two types:

|  | **Guides (feedforward)** | **Sensors (feedback)** |
|--|--|--|
| **Computational** | ESLint, TypeScript strict, dep-cruiser | CI (lint, test, build), pre-commit hooks |
| **Inferential** | CLAUDE.md, `.claude/rules/`, examples | AI code review, `/w-review` subagent |

The steering loop: issue repeats in reviews → add to REVIEW_RULES → add to linter if possible → verify with `/w-harness`.

## Commands

### `/w-harness` — Full audit

Audit all six layers, output a scorecard with recommendations.

### `/w-harness init` — Bootstrap

Create starter harness files from templates for a new project. Detects language, framework, and existing tooling.

### `/w-harness <area>` — Focused audit

Audit a single area in depth.

## Audit Steps

### 1. Detect project context

- What language/framework? (check `package.json`, `Cargo.toml`, `pyproject.toml`, etc.)
- Is there already a `CLAUDE.md`? `.claude/rules/`? `REVIEW_RULES.md`?
- What linter is configured? (`eslint`, `biome`, `ruff`, `clippy`, etc.)
- Is there CI? What does it check?
- Are there workflow skills? (`.claude/commands/w-*.md`)

### 2. Audit Guides (feedforward)

**Computational guides:**
- [ ] Linter configured with project-specific rules (not just defaults)?
- [ ] Linter has custom error messages that tell the agent HOW to fix?
- [ ] TypeScript/type checker in strict mode?
- [ ] Architecture boundaries enforced? (dep-cruiser, custom lint rules, structural tests)
- [ ] Import restrictions for project patterns? (`no-restricted-imports`)

**Inferential guides:**
- [ ] `CLAUDE.md` exists and is under 200 lines?
- [ ] Path-scoped rules in `.claude/rules/`? Each under 150 lines?
- [ ] Total always-loaded context under 800 lines?
- [ ] Progressive disclosure — detailed docs referenced, not inlined?
- [ ] `REVIEW_RULES.md` exists? Derived from real review data?
- [ ] Architecture documented with layer boundaries?
- [ ] Search-before-create rule documented? (biggest AI mistake)

### 3. Audit Sensors (feedback)

**Computational sensors:**
- [ ] CI pipeline with lint + type-check + test + build?
- [ ] Quality gates mandatory before commit? (defined in `/w-implement` or equivalent)
- [ ] Pre-commit or pre-push hooks configured?
- [ ] Dead code detection? (knip, tree-shaking analysis)
- [ ] Dependency audit? (npm audit, cargo audit)

**Inferential sensors:**
- [ ] AI code review in CI? (Claude Code Action, Copilot, CodeRabbit)
- [ ] Review references `REVIEW_RULES.md`?
- [ ] Generator/evaluator separation? (implementer ≠ reviewer, separate context)
- [ ] Self-review checklist in implementation workflow?
- [ ] Human review checkpoint defined?

### 4. Audit the steering loop

- [ ] `REVIEW_RULES.md` has source references (which PRs drove each rule)?
- [ ] Rules have severity levels (critical/important/suggestion)?
- [ ] Every critical rule has linter enforcement where possible?
- [ ] `eslint-disable` / `noqa` / `allow` count is low and justified?
- [ ] Rules updated within last 3 months or last 20 PRs?

### 5. Audit continuous health (drift detection)

- [ ] Scheduled harness audit? (cron, monthly manual)
- [ ] Dead export/dependency detection? (knip, depcheck)
- [ ] Documentation freshness checks?
- [ ] Review comment trend tracked? (decreasing over time = harness working)

### 6. Measure

| Metric | How | Target |
|--------|-----|--------|
| Context budget | `wc -l CLAUDE.md .claude/rules/*.md REVIEW_RULES.md CODE_REVIEW.md` | < 800 lines |
| Critical rule coverage | Count 🔴 rules with linter enforcement | 100% |
| eslint-disable count | `grep -rn "eslint-disable" --include="*.ts" \| wc -l` | Low, justified |
| Review comments/PR | `gh pr list --state merged --limit 10` + count comments | Decreasing |
| Lint exit code | Run linter | 0 (clean) |

## Output Format

```
## Harness Audit: [project-name]

### Overall: [MATURE / DEVELOPING / MINIMAL / NONE]

### Guides (feedforward)
| Type | Component | Status | Notes |
|------|-----------|--------|-------|
| Computational | Linter | OK/WEAK/MISSING | ... |
| Computational | Type checker | OK/MISSING | ... |
| Computational | Architecture boundaries | OK/MISSING | ... |
| Inferential | CLAUDE.md | OK/BLOATED/MISSING | ... |
| Inferential | Path-scoped rules | OK/MISSING | ... |
| Inferential | REVIEW_RULES.md | OK/STALE/MISSING | ... |

### Sensors (feedback)
| Type | Component | Status | Notes |
|------|-----------|--------|-------|
| Computational | CI pipeline | OK/PARTIAL/MISSING | ... |
| Computational | Quality gates | OK/MISSING | ... |
| Computational | Drift detection | OK/MISSING | ... |
| Inferential | AI code review | OK/MISSING | ... |
| Inferential | Gen/eval separation | OK/MISSING | ... |

### Steering Loop: [ACTIVE / PASSIVE / NONE]
- Rules last updated: [date]
- Critical rules with linter enforcement: X/Y
- Review comment trend: [decreasing/flat/increasing]

### Metrics
| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Context budget | X lines | < 800 | OK/OVER |
| Critical rule coverage | X% | 100% | OK/GAP |
| eslint-disable count | X | Low | OK/HIGH |

### Top 3 Improvements
1. [highest impact, specific action]
2. ...
3. ...
```

## Bootstrap (`/w-harness init`)

When initializing a new project harness:

1. Detect language and framework
2. Copy appropriate templates from `templates/`
3. Customize `CLAUDE.md` with project-specific stack and structure
4. Set up linter with `no-restricted-imports` or equivalent
5. Create starter `REVIEW_RULES.md` with 5-10 universal rules
6. Create workflow skills (`/w-implement`, `/w-review`, `/w-pr`)
7. Set up CI with quality gates
8. Print: "Harness bootstrapped. Run `/w-harness` after 10 PRs to tune."

## Rules

- This skill improves the harness, not the product code
- Impossible > inadvisable > documented (linter > REVIEW_RULES > CLAUDE.md)
- Total context budget (always-loaded) stays under 800 lines
- Every change to harness files: verify linter still passes
- Don't over-engineer on day 1 — start minimal, let PR reviews drive growth
