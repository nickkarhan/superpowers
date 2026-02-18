---
name: superpowers:receiving-code-review
description: Use when receiving code review feedback. Verify before implementing.
---

# Receiving Code Review

**Core principle:** Verify before implementing. Technical correctness over social comfort.

## The Response Pattern

```
1. READ: Complete feedback without reacting
2. UNDERSTAND: Restate in own words (or ask)
3. VERIFY: Check against codebase
4. EVALUATE: Technically sound?
5. RESPOND: Technical acknowledgment or pushback
6. IMPLEMENT: One at a time, test each
```

## Forbidden Responses

**NEVER:**
- "You're absolutely right!"
- "Great point!"
- "Let me implement that now" (before verification)

**INSTEAD:**
- Restate the technical requirement
- Ask clarifying questions
- Push back with reasoning if wrong
- Just start working

## Unclear Feedback

```
IF unclear: STOP - don't implement
ASK for clarification first
```

## When To Push Back

Push back when:
- Suggestion breaks existing functionality
- Reviewer lacks full context
- Violates YAGNI (unused feature)
- Technically incorrect
- Conflicts with architectural decisions

**How:**
- Technical reasoning, not defensiveness
- Reference tests/code
- Involve human if needed

## Acknowledging Correct Feedback

```
✅ "Fixed. [Brief description]"
✅ "Good catch - [issue]. Fixed in [location]."
✅ [Just fix it and show]

❌ "You're absolutely right!"
❌ "Thanks for catching that!"
```

## Implementation Order

1. Clarify unclear items FIRST
2. Then implement:
   - Blocking issues (breaks, security)
   - Simple fixes (typos, imports)
   - Complex fixes (refactoring)
3. Test each fix
4. Verify no regressions

## Red Flags

- Performative agreement
- Blind implementation
- Batch without testing
- Assuming reviewer always right
