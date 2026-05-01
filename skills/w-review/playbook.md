# Code Review — Playbook

## Generator/evaluator separation

This is the single most impactful pattern in AI-assisted development.

**The problem:** When the same agent implements and reviews, it has context about _why_ decisions were made. This creates blind spots — it justifies its own choices instead of evaluating them objectively. In testing across hundreds of PRs, self-review catches ~60% of issues. Independent review catches ~85%.

**The fix:** Spawn a separate review agent with a fresh context window. It only sees the diff and the rules. No implementation context, no justification bias.

In Claude Code, this means using the `Agent` tool — not reviewing in the same conversation. The subagent loads REVIEW_RULES.md and CODE_REVIEW.md fresh, without the implementation history.

## The review stack

A mature project has three layers of review:

| Layer | Type | When | What it catches |
|-------|------|------|----------------|
| Self-review | Inferential (biased) | During implementation | Mechanical violations (wrong imports, console.log) |
| Subagent review | Inferential (independent) | After implementation, before PR | Semantic issues (duplicates, missing tests, architecture) |
| CI review | Inferential + computational | On PR creation | Everything above + what the human harness missed |
| Human review | Inferential (expert) | On PR | Architecture, business logic, taste, product fit |

Each layer catches what the previous one misses. The goal is that human review focuses on architecture and product decisions — not "did you use the right import?"

## What makes a good review

From CODE_REVIEW.md patterns:

**Be specific:** `"Add loading spinner during payment (UX)"` not `"This could be better"`

**Review all dimensions:**
- **CODE**: Security, correctness, performance, maintainability
- **UX/UI**: User flow, feedback states, mobile, accessibility
- **PRODUCT**: Solves the stated problem? Business logic correct?

**Priority levels:**
- **Critical (block merge)**: Security, data loss, breaking flows
- **Important (fix before merge)**: Missing states, poor UX, performance
- **Minor (can fix later)**: Polish, clarity, coverage gaps

**Conciseness:** 3-7 comments per PR. More than that and nothing gets fixed.

## The feedback loop

Every review comment that repeats across PRs is a harness bug:

1. Comment appears once → fix in the PR
2. Comment appears twice → add to REVIEW_RULES.md
3. Comment appears three times → add to linter if possible
4. Run `/w-harness` to verify the rule is working

This is the steering loop — reviews drive harness improvements, which reduce future reviews.
