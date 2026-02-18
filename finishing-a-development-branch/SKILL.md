---
name: superpowers:finishing-a-development-branch
description: Use after all tasks complete, before considering done.
---

# Finishing a Development Branch

**Announce:** "Using finishing-a-development-branch."

## Pre-Flight Checklist

- [ ] All tasks complete
- [ ] All tests passing
- [ ] Code reviewed (spec + quality)
- [ ] No debug code left
- [ ] No commented-out dead code
- [ ] Commit history clean and atomic

## Steps

### 1. Run Full Test Suite

```
pytest / npm test / cargo test
```

Anything failing? Fix or document why it's expected.

### 2. Review Changes

```
git diff main...HEAD --stat
```

Does each file make sense in this PR?

### 3. Check for Leftovers

- `console.log` / `print` statements
- `TODO` comments (legitimate ones OK)
- Dead code
- Debug flags

### 4. Squash vs Rebase

**Squash** if: Many small commits, messy history
**Rebase** if: Clean, logical commit sequence

### 5. Write PR Description

```
## What
[One sentence]

## Why
[Problem this solves]

## How
[Approach]

## Testing
[How verified]
```

### 6. Final Verification

- [ ] Tests pass in CI?
- [ ] Documentation updated?
- [ ] No secrets in code?
- [ ] Ready to merge?

## When NOT to Finish

- Tests are skipped/failing
- You don't understand what you built
- There's known tech debt with no ticket
- You can't explain the changes

## Red Flags

- "It probably works" → verify
- "I'll clean it up later" → do it now
- "Nobody will notice" → they will
- "Just one more thing" → that's scope creep
