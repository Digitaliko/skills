# Pull Request — Playbook

## What makes a good PR

A PR is a communication artifact. The reviewer has limited time and context. The PR description should answer three questions in 30 seconds:

1. **What** changed? (summary + bullet points)
2. **Why** did it change? (links to issue, business context)
3. **How** do I verify? (test steps or commands)

## PR size

Smaller PRs get better reviews and merge faster:

| Size | Files | Review quality | Merge speed |
|------|-------|---------------|-------------|
| S (1-5 files) | Focused | High — reviewer sees everything | Fast |
| M (5-15 files) | Feature-sized | Good — reviewer can follow the thread | Normal |
| L (15+ files) | Too big | Low — reviewer skims | Slow, more comments |

If a task produces an L-sized PR, consider splitting into sequential PRs.

## Draft PRs

Always create as draft first because:
- CI runs immediately — catches issues before human review
- AI code review bot can comment before you mark ready
- You can push follow-up commits without notifying reviewers
- Signals "not ready for human eyes yet"

Mark as "Ready for review" only after CI passes and AI review is clean.

## Conventional commit titles

The PR title becomes the merge commit message. Use conventional prefixes:

- `feat:` — new user-facing capability
- `fix:` — bug fix
- `refactor:` — code restructuring, no behavior change
- `chore:` — tooling, deps, CI
- `docs:` — documentation

Include issue number: `feat: add payment retry logic (#123)`

## Linking issues

`Closes #XXX` in the PR body auto-closes the issue on merge. This keeps the issue tracker clean and creates a traceable link from issue → PR → commits.
