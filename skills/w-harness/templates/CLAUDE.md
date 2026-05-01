# CLAUDE.md — [Project Name]

## Project

**[Project Name]** — [one-line description].

**Tech Stack:** [framework], [language], [database], [UI library], [package manager]

## Build Commands

```bash
[pkg] dev              # Development server
[pkg] build            # Production build
[pkg] test             # Run tests
[pkg] lint             # Linter
[pkg] type-check       # Type checking
```

## Quality Gate (run before marking work complete)

```bash
[pkg] ci               # runs: lint + type-check + test
```

## Project Structure

```
[fill in key directories and their purpose]
```

## Import Patterns

- **Path alias**: Use `@/` for all internal imports
- **Components**: `import { Button } from '@/components/ui/button'`

## Key Rules for AI

1. **Search before creating** — grep for existing utils, hooks, components before writing new ones
2. **Follow existing patterns** — check similar files before implementing
3. **Use path aliases** — never relative imports beyond one level
4. **No `any` type** — use proper TypeScript typing
5. **Run quality gates** — all must pass before commit

## Detailed Rules

Domain-specific rules are in `.claude/rules/`:
- [list your rule files and what they cover]
