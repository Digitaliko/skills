Start work on a task. Entry point for all feature work.

Accepts:
- `/w-task #XXX` — start from a GitHub issue
- `/w-task <description>` — start from plain text
- `/w-task` — will ask what to work on

## Workflow chain

```
[/w-task] → /w-implement → /w-review → /w-pr
```

## Steps

1. **Identify the task**:
   - **Issue number**: `gh issue view <number> --json title,body,labels,assignees`
   - **Plain text**: Use as task description
   - **Nothing**: Ask the user

2. **Estimate complexity**:

   | Size | Files | Signals | Action |
   |------|-------|---------|--------|
   | **S** | 1-3 | Single tweak, copy change | Proceed to `/w-implement` |
   | **M** | 4-10 | New component, endpoint, page | Proceed to `/w-implement` |
   | **L** | 10+ | New feature area, shared logic | Plan first (`EnterPlanMode`) |
   | **XL** | Cross-cutting | Architecture changes, multi-system | Plan first, get human approval |

3. **For L/XL — plan before building**:
   - `EnterPlanMode` to explore the codebase read-only
   - Design the implementation approach
   - Present plan for human approval via `ExitPlanMode`
   - Only proceed after approval

4. **Create feature branch** (if not already on one):
   - `git checkout -b feature/short-description origin/main`

5. **Create tasks** using `TaskCreate` to break work into trackable steps.

6. **Print summary and next step**:
   ```
   Branch:     feature/short-description
   Complexity: M (4-10 files)

   Next: /w-implement to start coding
   ```

## Rules

- Branch from `main` (or project's default branch)
- L/XL: always plan first — no execution without approval
- Use `TaskCreate` for subtask tracking
- Use kebab-case for branch names
