Run an **independent code review** before creating the PR.

**CRITICAL: This review MUST run as a separate subagent** with its own context window. The implementer cannot review their own work — they skew positive.

Accepts: `/w-review` (reviews current branch changes vs main).

## Workflow chain

```
/w-task → /w-implement → [/w-review] → /w-pr
```

## Why a separate agent?

Generator/evaluator separation: the implementation agent has context about _why_ it made decisions, making it blind to problems. The review agent only sees _what_ was produced and judges against the rules.

## Steps

1. **Check current state**:
   - `git diff main...HEAD --stat` to see what changed
   - If no changes vs main, stop: "Nothing to review."

2. **Spawn a review subagent** using the `Agent` tool:

   ```
   Agent({
     description: "Independent code review",
     prompt: "You are a code reviewer. You have NO context about why
       these changes were made — judge only what you see.

       1. Read REVIEW_RULES.md — your primary checklist
       2. Read CODE_REVIEW.md — review process and output format
       3. Run git diff main...HEAD to see all changes
       4. Run the project's quality gates (lint, type-check, test)
       5. Check each changed file against REVIEW_RULES.md

       Output format:
       🔴 Critical Issues / 🟡 Important Issues / 🟢 Suggestions / ✅ What's Good
       Quality gates: Lint OK/FAIL | Types OK/FAIL | Tests OK/FAIL"
   })
   ```

3. **Relay the subagent's review** to the user as-is. Do not filter or soften.

4. **If critical violations**: Fix them, then offer to re-run `/w-review`.

5. **Print next step**: `Next: /w-pr to create the pull request`

## Rules

- **ALWAYS use Agent tool** — never review in the same context as implementation
- If critical violations exist, fix before `/w-pr`
- The review mirrors what CI code review will catch — fix now, not in PR comments
