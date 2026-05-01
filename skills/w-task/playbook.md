# Task Entry — Playbook

## Why complexity scoring matters

AI agents default to "just start coding." This works for S tasks but causes chaos for L/XL:
- Agent makes architectural decisions without alignment
- Rework cost scales with change size
- Human review becomes overwhelming when 30+ files changed

Complexity scoring is a **circuit breaker** — it forces planning before big changes and lets small changes flow fast.

## The complexity heuristic

Size estimation is based on **file count** and **signals**, not time. Time is unpredictable with AI agents — a 20-file change might take 10 minutes or 2 hours depending on domain complexity.

| Size | What it means | Risk level |
|------|--------------|------------|
| S | Isolated change, single concern | Low — just do it |
| M | Multiple files, single feature | Medium — search-first, then implement |
| L | Cross-file feature, shared logic | High — plan the approach, identify boundaries |
| XL | Architectural, cross-cutting | Very high — human must approve approach |

## When to escalate

The agent should stop and ask when:
- The task touches auth, payments, or security boundaries
- The change requires database migrations
- The implementation approach has multiple valid alternatives
- The scope seems larger than what was asked

## Branch strategy

Feature branches keep work isolated and reviewable. Convention:
- `feature/short-description` for new features
- `fix/short-description` for bug fixes
- `chore/short-description` for maintenance

Keep branch names short, descriptive, kebab-case. The branch name appears in PR titles and git history.
