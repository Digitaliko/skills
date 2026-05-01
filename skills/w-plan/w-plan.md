Structured planning before implementation. Use for L/XL complexity tasks.

Accepts: `/w-plan` (plan current task) or `/w-plan <description>`.

## Workflow chain

```
[/w-plan] → /w-task → /w-implement → /w-review → /w-pr
```

## When to plan

| Complexity | Plan? | Why |
|-----------|-------|-----|
| S (1-3 files) | No | Just do it — planning costs more than rework |
| M (4-10 files) | Maybe | Quick mental model, no formal doc needed |
| L (10+ files) | Yes | Multiple components, need to identify boundaries |
| XL (cross-cutting) | Yes + approval | Architectural impact, human must validate approach |

## Steps

1. **Understand the goal**:
   - Read the issue/task description
   - Identify acceptance criteria
   - Clarify unknowns — ask the human if ambiguous

2. **Explore the codebase** (read-only — use `EnterPlanMode`):
   - Map relevant files and modules
   - Identify existing patterns to follow
   - Find code that will need to change
   - Check for potential conflicts with in-progress work

3. **Design the approach**:
   - List files to create/modify
   - Identify the dependency order (what to build first)
   - Flag risks: migrations, breaking changes, external dependencies
   - Note alternatives considered and why rejected

4. **Present the plan**:
   ```
   ## Plan: [task description]

   ### Approach
   [2-3 sentences on the strategy]

   ### Changes
   1. [file/module] — [what and why]
   2. [file/module] — [what and why]

   ### Risks
   - [risk] — [mitigation]

   ### Estimated complexity: [S/M/L/XL]

   ### Questions for human
   - [anything that needs a decision]
   ```

5. **Get approval** (for L/XL), then hand off to `/w-task` or `/w-implement`.

## Rules

- Planning is read-only — don't write code during planning
- Keep plans concise — 20-40 lines, not a design doc
- Flag unknowns explicitly — better to ask than guess
- Plans are ephemeral — they live in the conversation, not committed to repo
