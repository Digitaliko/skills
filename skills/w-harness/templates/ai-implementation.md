# AI Implementation Protocol

Rules for AI agents writing or modifying code. Place in `.claude/rules/`.

## Phase 1: Search Before Writing

**MANDATORY** — Before creating ANY new utility, hook, helper, or component:

1. Grep `lib/` for similar functionality
2. Grep `hooks/` for existing hooks
3. Grep `components/` for existing components
4. Check existing routers/controllers for patterns

If something similar exists, **use it or extend it**. This is the #1 most common AI mistake.

## Phase 2: Implementation

Verify each change against project patterns. Common checks:

| Pattern | Correct | Wrong |
|---------|---------|-------|
| Imports | Path aliases (`@/`) | Deep relative (`../../../`) |
| Types | Strict TypeScript | `any` |
| Logging | Remove or proper logger | `console.log` |
| Config | Environment variables | Hardcoded values |
| Functions 3+ params | Object argument | Positional params |

## Phase 3: Self-Review

After implementation, check every changed file against `REVIEW_RULES.md`. All critical rules must pass. All important rules should pass.

## Phase 4: Quality Gates (MANDATORY)

Run the project's quality gate command. ALL must pass.

```bash
# Typical: lint + type-check + test
pnpm ci    # or: npm run ci / make check / cargo check
```

**Max 3 self-fix rounds.** If still failing after 3 rounds, stop and ask the human.

## Generator/Evaluator Separation

The agent that implements code must NOT be the same agent that reviews it. Use a separate subagent with fresh context for review.

## What NOT to Do

- **NEVER skip quality gates**
- **NEVER do "while we're here" refactoring** — stay focused on the task
- **NEVER touch files unrelated to the task**
