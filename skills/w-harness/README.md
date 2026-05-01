# w-harness — Harness Engineering Skill

Audit and improve AI agent harnesses for any project. Based on the harness engineering frameworks from [Thoughtworks](https://martinfowler.com/articles/harness-engineering.html) and [OpenAI](https://openai.com/index/harness-engineering/).

## Install

Copy into your project:

```bash
cp w-harness.md your-project/.claude/commands/w-harness.md
```

## Usage

```bash
# Full audit
/w-harness

# Bootstrap harness for a new project
/w-harness init

# Audit specific area
/w-harness guides
/w-harness sensors
/w-harness evals
```

## What it audits

The skill maps your project against a 2x2 framework:

- **Guides** (feedforward) — what steers the agent before it acts
  - *Computational:* linter rules, type checker, architecture boundaries
  - *Inferential:* CLAUDE.md, path-scoped rules, REVIEW_RULES.md
- **Sensors** (feedback) — what catches mistakes after the agent acts
  - *Computational:* CI pipeline, quality gates, drift detection
  - *Inferential:* AI code review, generator/evaluator separation

Plus the **steering loop** — how review feedback flows back into the harness.

## Templates

The `templates/` directory contains starter files for new projects:

- `CLAUDE.md` — slim project instructions (~80 lines)
- `REVIEW_RULES.md` — starter review rules (10 universal rules)
- `CODE_REVIEW.md` — review process and output format
- `ai-implementation.md` — implementation protocol for AI agents

These are starting points — customize for your stack and project.

## Reference Implementation

See [SlovenskaZnamka.sk](https://github.com/Digitaliko/slovenskaznamka-web) for a production harness:
- 8 path-scoped rule files (944 total lines)
- ESLint with custom `no-restricted-imports` and remediation messages
- REVIEW_RULES.md derived from 393 real PR review comments
- Claude Code Action review in CI referencing REVIEW_RULES.md
- Generator/evaluator separation via subagent
- Closed-loop: PR pattern → REVIEW_RULES → ESLint enforcement
