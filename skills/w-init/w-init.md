Bootstrap the full AI agent skill chain for a new project.

Accepts: `/w-init` (auto-detect) or `/w-init <stack>` (e.g., `nextjs`, `python`, `rust`).

## What it does

Sets up the complete harness for a project:
1. Creates `CLAUDE.md` from template, customized for detected stack
2. Creates `.claude/rules/ai-implementation.md`
3. Creates starter `REVIEW_RULES.md` (10 universal rules)
4. Creates `CODE_REVIEW.md` (review process template)
5. Installs workflow skills: `w-task`, `w-implement`, `w-review`, `w-pr`
6. Configures linter with basic AI-safe rules
7. Optionally sets up CI code review workflow

## Steps

1. **Detect the project**:
   - Check for `package.json` (Node/JS/TS)
   - Check for `Cargo.toml` (Rust)
   - Check for `pyproject.toml` / `requirements.txt` (Python)
   - Check for `go.mod` (Go)
   - Identify framework: Next.js, SvelteKit, FastAPI, Actix, etc.
   - Identify package manager: pnpm, npm, bun, cargo, uv, pip
   - Identify linter: eslint, biome, ruff, clippy
   - Identify test runner: vitest, jest, pytest, cargo test

2. **Create project CLAUDE.md**:
   - Fill template with detected stack, commands, structure
   - Keep under 200 lines
   - Reference `.claude/rules/` for detailed conventions

3. **Create `.claude/rules/ai-implementation.md`**:
   - Search-first protocol
   - Self-review checklist (references REVIEW_RULES.md)
   - Quality gate commands for detected stack
   - Max 3 self-fix rounds rule

4. **Create starter `REVIEW_RULES.md`**:
   - 10 universal rules (no `any`, no secrets, search-first, etc.)
   - Severity levels (critical/important/suggestion)
   - "Updating These Rules" section for the steering loop

5. **Create `CODE_REVIEW.md`**:
   - Review process and priority levels
   - Output format template
   - Conciseness guidelines

6. **Install workflow skills**:
   - Copy `w-task.md`, `w-implement.md`, `w-review.md`, `w-pr.md` to `.claude/commands/`

7. **Configure linter** (if eslint/biome detected):
   - Add `no-console` rule
   - Add `no-restricted-imports` for project patterns (if identifiable)
   - Ensure strict TypeScript (if tsconfig exists)

8. **Print summary**:
   ```
   Harness bootstrapped for [project-name] ([stack])

   Created:
     CLAUDE.md (X lines)
     .claude/rules/ai-implementation.md
     REVIEW_RULES.md (10 starter rules)
     CODE_REVIEW.md
     .claude/commands/w-task.md
     .claude/commands/w-implement.md
     .claude/commands/w-review.md
     .claude/commands/w-pr.md

   Next steps:
   1. Review and customize CLAUDE.md for your project
   2. Add project-specific rules to .claude/rules/
   3. Start work with /w-task
   4. After 10 PRs, run /w-harness to tune the harness
   ```

## Rules

- Don't over-customize on day 1 — start with templates, let PR reviews drive growth
- Keep CLAUDE.md under 200 lines — reference rules files for details
- The starter REVIEW_RULES.md has universal rules only — project-specific rules come from real review data
- If the project already has harness files, offer to merge rather than overwrite
