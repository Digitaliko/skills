Create a **draft PR** targeting the default branch.

Accepts: `/w-pr` (uses current branch context).

## Workflow chain

```
/w-task → /w-implement → /w-review → [/w-pr]
```

## Steps

1. **Check current state**:
   - `git status` — warn if uncommitted changes
   - `git log main..HEAD --oneline` — commits in the PR
   - `git diff main...HEAD --stat` — changed files summary

2. **Push branch if needed**:
   - Check if remote tracking exists
   - If not: `git push -u origin HEAD`
   - If tracking exists and ahead: `git push`

3. **Generate PR title and body**:
   - Title: `feat: Brief description (#XXX)` — under 70 chars
   - Use conventional commit prefix matching the primary change
   - Body: concise, structured, links issue

4. **Create draft PR**:

   ```bash
   gh pr create --draft --base main --title "feat: Description (#XXX)" --body "$(cat <<'EOF'
   ## Summary

   1-2 sentences. Closes #XXX.

   ## What Changed

   - Key changes as bullet points

   ## How to Test

   Steps or commands to verify.
   EOF
   )"
   ```

5. **Print result**:
   ```
   PR created: <url>
   Next: Mark as "Ready for review" to trigger CI code review.
   ```

## Rules

- **Always target default branch** (usually `main`)
- **Always create as draft** — use `--draft`
- **Keep description concise** — 20-40 lines max, bullet points
- Include `Closes #XXX` to auto-close the issue on merge
- Title under 70 characters
