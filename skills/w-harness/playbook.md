# Harness Engineering Playbook

> **Agent = Model + Harness.** The harness is everything that isn't the model: rules, linter config, workflows, skills, hooks, feedback loops. When AI produces bad output, the fix is in the harness, not the prompt.

## Core Concepts

### The 2x2 Framework

Every harness control is either a **guide** (feedforward — steers before action) or a **sensor** (feedback — corrects after action), and either **computational** (deterministic, fast) or **inferential** (semantic, slower).

|  | Guides (feedforward) | Sensors (feedback) |
|--|--|--|
| **Computational** | Linters, type checkers, architecture tests, import restrictions | CI pipeline, pre-commit hooks, test suites, dead code detection |
| **Inferential** | CLAUDE.md, rules files, examples, architecture docs | AI code review, review subagents, human review |

**Why both dimensions matter:**
- Feedback-only = agent keeps repeating the same mistakes
- Feedforward-only = rules are encoded but you never know if they work
- Computational-only = catches syntax but misses semantics
- Inferential-only = catches semantics but non-deterministically

### The Steering Loop

The harness improves through a closed loop:

1. **Human or bot flags a pattern** in a PR review
2. **Pattern repeats 2+ times** across different PRs
3. **Add to REVIEW_RULES.md** with source references and severity
4. **If lintable** — add to linter config (making it impossible beats documenting it)
5. **Audit periodically** — run `/w-harness` to check coverage

### The Escalation Ladder

How to encode rules, from strongest to weakest:

1. **Impossible** — linter error, type system constraint, architectural boundary test
2. **Inadvisable** — linter warning, REVIEW_RULES.md with severity, CI review check
3. **Documented** — CLAUDE.md rule, path-scoped rule file, code comment
4. **Implicit** — hope the agent figures it out (this is where bugs come from)

Always push rules UP the ladder. If it's documented, can you make it inadvisable? If it's inadvisable, can you make it impossible?

## The Six Layers

### 1. Context Layer — What the agent knows

| Component | Purpose | Budget |
|-----------|---------|--------|
| `CLAUDE.md` | Core project identity, stack, key commands | < 200 lines |
| `.claude/rules/*.md` | Domain-specific rules, loaded by path | < 150 lines each |
| `REVIEW_RULES.md` | Codified review checklist from real PRs | No limit (reference doc) |
| `CODE_REVIEW.md` | Review process and output format | < 100 lines |

**Total always-loaded context: < 800 lines.** Beyond this, models start ignoring rules.

**Progressive disclosure:** `CLAUDE.md` is the table of contents, not the encyclopedia. It points to deeper docs. Path-scoped rules load only when the agent touches relevant files.

**Anti-patterns:**
- Monolithic 1000+ line CLAUDE.md (agent ignores half)
- Duplicating rules across files (contradictions, drift)
- Rules without source references (can't verify or update)

### 2. Constraint Layer — What the agent can't do

| Tool | What it enforces | Example |
|------|-----------------|---------|
| `no-restricted-imports` | Import patterns | Ban `next/link`, enforce `@/i18n/navigation` |
| `no-console` | No debug logging | Allow `warn` and `error` only |
| `max-params` | Function signatures | Force object arguments over positional |
| Type checker strict mode | Type safety | Catch `any`, missing types |
| Architecture tests | Module boundaries | `components/` can't import `server/` |
| Custom linter rules | Project patterns | Services can't import Prisma directly |

**Key insight from OpenAI:** Write custom lint error messages that tell the agent HOW to fix the issue. The error message is "positive prompt injection" — it gets injected into the agent's context when the lint fails, steering the self-correction.

```json
{
  "name": "@/lib/prisma",
  "message": "Services must receive Prisma as a parameter. Pass ctx.prisma from the tRPC procedure."
}
```

### 3. Tool Layer — What the agent can use

| Component | Purpose |
|-----------|---------|
| Workflow skills | Structured task chains: `/w-task → /w-implement → /w-review → /w-pr` |
| MCP servers | External knowledge (issue tracker, docs, browser) |
| CLI tools | System access (gh, pnpm, vercel, etc.) |
| Quality gate scripts | `pnpm ci`, `make check`, deterministic verification |

**Principle:** 10 focused tools > 50 overlapping ones.

### 4. Feedback Loop Layer — How mistakes get corrected

| Stage | Type | Purpose |
|-------|------|---------|
| Self-review | Inferential | Agent checks own work against REVIEW_RULES |
| Quality gates | Computational | Lint + test + build, mandatory before commit |
| AI code review | Inferential | CI catches what self-review misses |
| Human review | Inferential | Architecture, business logic, taste |

**Generator/evaluator separation** (critical): The agent that writes code MUST NOT be the same agent that reviews it. Self-review skews positive — the implementer has context about WHY decisions were made, making it blind to problems. The reviewer only sees WHAT was produced.

In Claude Code: use the `Agent` tool to spawn a review subagent with fresh context.

### 5. Memory Layer — Persistence across sessions

| Component | Purpose |
|-----------|---------|
| Auto-memory | Per-session learnings (preferences, patterns) |
| Task docs | Per-feature context and requirements |
| Session artifacts | Structured handoff for next session |

**Promotion rule:** Patterns that appear 3+ times in auto-memory should be promoted to `.claude/rules/`.

### 6. Evaluation Layer — Measuring harness effectiveness

| Metric | Target | How to measure |
|--------|--------|---------------|
| Review comments per PR | Decreasing | `gh` API — count over last 10-20 PRs |
| Critical rule coverage | 100% | REVIEW_RULES 🔴 rules with linter enforcement |
| Context budget | < 800 lines | `wc -l` across always-loaded files |
| eslint-disable count | Low, justified | `grep -rn "eslint-disable"` |
| Lint exit code | Clean (0) | Run linter |

**If you can't measure it, you can't improve it.**

## Implementation Phases

### Phase 1: Foundation (day 1)

- [ ] Slim `CLAUDE.md` (< 200 lines) — project identity, stack, commands
- [ ] `.claude/rules/code-standards.md` — language conventions, imports, logging
- [ ] Linter with `strict` mode and `no-console`
- [ ] One workflow skill: `/w-implement` with quality gates

### Phase 2: Workflow (week 1)

- [ ] Full skill chain: `/w-task → /w-implement → /w-review → /w-pr`
- [ ] Starter `REVIEW_RULES.md` (5-10 rules from experience or common patterns)
- [ ] CI pipeline: lint + test + build
- [ ] AI code review in CI (Claude Code Action or similar)

### Phase 3: Tuning (after first 10 PRs)

- [ ] Analyze review comments — what keeps repeating?
- [ ] Extract patterns into path-scoped `.claude/rules/` files
- [ ] Add ESLint rules for any critical pattern that can be linted
- [ ] Create `ai-implementation.md` with search-first + self-review protocol

### Phase 4: Continuous improvement (ongoing)

- [ ] Run `/w-harness` monthly
- [ ] Promote auto-memory patterns to rules (3+ appearances)
- [ ] Add REVIEW_RULES entries when same comment appears twice
- [ ] Track metrics — review comments per PR should decrease

## Sources

- [Thoughtworks: Harness Engineering for Coding Agent Users](https://martinfowler.com/articles/harness-engineering.html) — Birgitta Bockeler, April 2026
- [OpenAI: Harness Engineering](https://openai.com/index/harness-engineering/) — Ryan Lopopolo, February 2026
- [Anthropic: Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Anthropic: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Addy Osmani: Agent Harness Engineering](https://addyosmani.com/blog/agent-harness-engineering/)
- [LangChain: The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)
