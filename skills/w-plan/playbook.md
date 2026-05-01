# Planning — Playbook

## When planning is waste

Planning has a cost. For small tasks, the planning takes longer than the rework if you got it wrong. The complexity scoring in `/w-task` exists to prevent over-planning.

**S tasks:** Just start. If you're wrong, the fix is 5 minutes.

**M tasks:** A quick mental model ("I'll modify these 3 files, following the pattern from X") is enough. No formal plan needed.

**L/XL tasks:** Planning saves time. A wrong architecture decision at this scale means rewriting 10+ files.

## What makes a good plan

A good plan answers:
1. **What's the approach?** — not the implementation details, but the strategy
2. **What files change?** — the blast radius
3. **What's the dependency order?** — what to build first
4. **What could go wrong?** — risks and mitigations
5. **What needs a human decision?** — don't guess on architecture

A bad plan is either too detailed (pseudo-code for every function) or too vague ("I'll implement the feature"). The sweet spot is strategy + file list + risks.

## Read-only exploration

During planning, use `EnterPlanMode` or equivalent to explore without modifying. This prevents the common failure mode of "I started implementing during planning and now I'm committed to an approach I haven't validated."

Read-only exploration means:
- Reading files to understand patterns
- Searching for existing code to reuse
- Mapping module boundaries
- Understanding data flow

NOT:
- Creating files
- Editing code
- Running generators
- Installing packages

## Alternatives considered

Document why you chose approach A over B. This helps:
- The human reviewer understand your reasoning
- Future agents working on the same area
- You, if approach A fails and you need to fall back to B

Keep it to 1-2 sentences: "Considered X but rejected because Y."
