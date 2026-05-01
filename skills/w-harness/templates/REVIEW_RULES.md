# Review Rules

Project-specific review rules. Start with these universals, then grow from real PR review comments.

**How to use**: Review PRs against these rules. Reference by number in comments (e.g. `[RULE #1]`).

Last updated: [date]

---

## Critical (block merge)

### 1. No `any` type
Use proper TypeScript types, `unknown` + narrow, or inference. `any` disables type checking downstream.

### 2. No hardcoded secrets
API keys, passwords, tokens must come from environment variables. Never commit `.env` files.

### 3. Validate at system boundaries
User input, external API responses, and environment variables must be validated. Trust internal code.

---

## Important (fix before merge)

### 4. Search before creating
Before creating any utility, hook, or component — search the codebase for existing equivalents. Extend, don't duplicate.

### 5. No console.log in production
Remove debug logging. Use a proper logger or remove entirely. `console.warn` and `console.error` are acceptable.

### 6. Use project import aliases
Use `@/` path aliases. Never deep relative imports (`../../../`).

### 7. Object arguments for 3+ parameters
Functions with 3+ parameters take a single options object. Self-documenting, order-independent.

---

## Suggestions (fix, can merge)

### 8. Return null for absence
When a function fails to find data, return `null` — not `""`. Empty string is truthy and hides failures.

### 9. Tests for business logic
Domain-specific logic (calculations, validation, formatting) needs tests.

### 10. No unnecessary abstraction
Three similar lines are better than a premature utility function. Only abstract when the pattern is proven.

---

## Updating These Rules

This is a living document. It grows from real PR reviews:

1. **Human or bot flags a pattern** in a PR review
2. **Pattern repeats 2+ times** across different PRs
3. **Add it here** with source PRs and correct priority level
4. **If it can be linted** — add to linter config (impossible > documented)
