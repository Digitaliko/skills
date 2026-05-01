# Digitaliko Skills

Reusable AI agent skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Stack-agnostic, battle-tested on real client projects.

## What are skills?

Skills are structured prompts that Claude Code loads on demand via `/skill-name`. They encode workflows, checklists, and domain knowledge — turning a general-purpose model into a specialist for your task.

**Agent = Model + Harness.** These skills are part of the harness.

## Available Skills

| Skill | Purpose | Maturity |
|-------|---------|----------|
| [`w-harness`](skills/w-harness/) | Audit and improve AI agent harness | Production |

## Quick Start

### Option 1: Copy a skill into your project

```bash
# Copy the skill file into your project
cp skills/w-harness/w-harness.md your-project/.claude/commands/w-harness.md

# Copy supporting files if needed
cp skills/w-harness/templates/* your-project/
```

### Option 2: Reference as a submodule

```bash
git submodule add https://github.com/Digitaliko/skills.git .claude/skills-lib
```

Then symlink what you need:
```bash
ln -s .claude/skills-lib/skills/w-harness/w-harness.md .claude/commands/w-harness.md
```

## Harness Engineering Framework

Our skills are built on the harness engineering framework from [Thoughtworks](https://martinfowler.com/articles/harness-engineering.html) and [OpenAI](https://openai.com/index/harness-engineering/):

```
              Feedforward (Guides)          Feedback (Sensors)
            ┌───────────────────────┬───────────────────────────┐
Computa-    │ ESLint, TypeScript    │ CI pipeline, linters,     │
tional      │ strict, dep-cruiser   │ tests, build checks       │
            ├───────────────────────┼───────────────────────────┤
Inferen-    │ CLAUDE.md, rules/,    │ AI code review, /w-review │
tial        │ REVIEW_RULES.md       │ subagent, human review    │
            └───────────────────────┴───────────────────────────┘
```

**The steering loop:** When an issue repeats in PR reviews, improve the harness:
1. Pattern appears 2+ times in reviews
2. Add to `REVIEW_RULES.md` (documented)
3. Add to ESLint if lintable (enforced)
4. Run `/w-harness` to verify coverage

## Skill Structure

Each skill follows this structure:

```
skills/
└── w-harness/
    ├── w-harness.md          # The skill (copy to .claude/commands/)
    ├── README.md             # Usage docs
    ├── playbook.md           # Reference material
    └── templates/            # Starter files for new projects
        ├── CLAUDE.md
        ├── REVIEW_RULES.md
        ├── CODE_REVIEW.md
        └── ai-implementation.md
```

## Philosophy

- **Impossible > inadvisable > documented.** If a rule can be enforced by a linter, put it in the linter. If not, put it in REVIEW_RULES. Only document what can't be enforced.
- **Context budget matters.** Always-loaded rules should stay under 800 lines total. Use progressive disclosure — path-scoped rules load only when relevant.
- **Generator/evaluator separation.** The agent that writes code must NOT review it. Use a separate subagent with fresh context.
- **Closed-loop improvement.** Every human review comment that repeats is a harness bug.

## References

- [Thoughtworks: Harness Engineering for Coding Agent Users](https://martinfowler.com/articles/harness-engineering.html) (Birgitta Bockeler, April 2026)
- [OpenAI: Harness Engineering](https://openai.com/index/harness-engineering/) (Ryan Lopopolo, February 2026)
- [Anthropic: Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Addy Osmani: Agent Harness Engineering](https://addyosmani.com/blog/agent-harness-engineering/)

## Contributing

This is open source. If you've built skills that work well across projects, PRs are welcome.

## License

MIT

---

Built by [Digitaliko](https://digitaliko.com) — AI-native software development studio.
