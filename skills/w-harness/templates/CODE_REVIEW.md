# Code Review Process

Standard review process for AI code review bots and human reviewers. For project-specific rules, see `REVIEW_RULES.md`.

## Principles

- **80/20 Rule**: Focus on high-impact issues
- **Review all dimensions**: Code quality, UX/UI, product fit
- **Think like a user**, not just a developer

## Priority Levels

- **Critical (block merge)**: Security vulnerabilities, data loss, breaking user flows
- **Important (fix before merge)**: Missing loading/error states, i18n violations, poor UX, performance
- **Minor (can fix later)**: Code clarity, UI polish, test coverage gaps

## Review Dimensions

1. **CODE**: Security, correctness, performance, maintainability
2. **UX/UI**: User flow clarity, feedback states, mobile responsiveness, accessibility
3. **PRODUCT**: Solves the stated problem? Edge cases handled? Business logic correct?

## Checklist

For ALL changes:
- [ ] Check against `REVIEW_RULES.md`
- [ ] No hardcoded secrets
- [ ] Proper error handling

## Output Format

```
## Summary
[1-2 sentence assessment]

## Critical Issues
- [CODE/UX/PRODUCT] Issue with file:line reference

## Important Issues
- [Category] Issue description

## Suggestions
- [Category] Optional improvement
```

## Conciseness

- 3-7 comments per PR unless critical issues require more
- Be specific: `"Add loading spinner during payment (UX)"` not `"This could be better"`
