Implement the feature for the current task. Read requirements first, then build.

Accepts: `/w-implement` (uses current branch context).

## Workflow chain

```
/w-task → [/w-implement] → /w-review → /w-pr
```

## Steps

1. **Gather context**:
   - Read `CLAUDE.md` for project conventions
   - Read `REVIEW_RULES.md` for what reviewers will check
   - Read the task description (from issue, plan, or conversation)
   - Use `TaskCreate` to break implementation into subtasks

2. **Search the codebase** (MANDATORY — before writing ANY code):
   - Search for existing utilities, helpers, hooks
   - Search for existing components that do something similar
   - Check existing API patterns (routers, controllers, endpoints)
   - Check existing schemas and type definitions
   - **If something similar exists, USE IT or EXTEND IT**

3. **Implement**:
   - Follow `.claude/rules/` conventions (loaded automatically by path)
   - Track progress with `TaskUpdate` (in_progress → completed)
   - Follow patterns established in the codebase — check similar files first

4. **Self-review against REVIEW_RULES.md**:
   - Check every changed file against the project's review rules
   - All critical rules must pass
   - All important rules should pass

5. **Quality gates** (MANDATORY — all must pass):
   - Run the project's lint command
   - Run the project's type-check command
   - Run the project's test command
   - For M+ complexity: also run the build command
   - **Max 3 self-fix rounds.** If still failing, stop and ask the human.

6. **Commit** with conventional commits: `feat:`, `fix:`, `refactor:`, `chore:`

7. **Print next step**:
   ```
   Next: /w-review for independent code review, or /w-pr to create the PR
   ```

## Rules

- Search codebase BEFORE coding — don't create duplicates
- Use `TaskCreate`/`TaskUpdate` for progress tracking
- Quality gates are non-negotiable
- Stay focused on the task — no "while we're here" refactoring
- No files unrelated to the task
