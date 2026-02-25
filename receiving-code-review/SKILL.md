---
name: superpowers:receiving-code-review
description: Use when receiving code review feedback. Verify before implementing.
---

# Receiving Code Review

**Core principle:** Verify before implementing. Technical correctness over social comfort.

## The Response Pattern

```
1. READ — Complete feedback without reacting
2. UNDERSTAND — Restate in own words (or ask)
3. VERIFY — Check against codebase
4. EVALUATE — Is it technically sound?
5. RESPOND — Acknowledgment or pushback
6. IMPLEMENT — One at a time, test each
```

## When to Push Back

- Suggestion breaks existing functionality
- Reviewer lacks full context
- Violates YAGNI (building unused features)
- Technically incorrect
- Conflicts with architecture decisions

Push back with technical reasoning and evidence, not defensiveness.

## Implementation Order

1. Clarify anything unclear FIRST
2. Then implement:
   - Blocking issues (breaks, security)
   - Simple fixes (typos, imports)
   - Complex fixes (refactoring)
3. Test each fix individually
4. Verify no regressions

## Dispatching Fixes

For non-trivial fixes, use Claude Code:

```bash
exec pty:true workdir:<project> command:"claude 'Code review feedback to address:
[paste specific feedback]

Fix each issue, run tests after each fix.
Commit individually with descriptive messages.'"
```

## Acknowledgment Style

```
✅ "Fixed. [Brief description]"
✅ "Good catch — [issue]. Fixed in [location]."
✅ [Just fix it and show the result]

❌ "You're absolutely right!"
❌ "Great point!"
❌ "Thanks for catching that!"
```
