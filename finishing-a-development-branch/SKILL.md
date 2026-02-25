---
name: superpowers:finishing-a-development-branch
description: Use after all tasks complete, before considering done.
---

# Finishing a Development Branch

## Pre-Flight

- [ ] All tasks complete
- [ ] All tests passing (verified — not assumed)
- [ ] Code reviewed (spec + quality)
- [ ] No debug code left (`console.log`, `print`, debug flags)
- [ ] No commented-out dead code
- [ ] Commit history is clean

## Steps

### 1. Run Full Test Suite

```bash
exec workdir:<project> command:"npm test"  # or pytest, cargo test, etc.
```

Read the output. Anything failing → fix or document why it's expected.

### 2. Review Changes

```bash
git diff main...HEAD --stat
```

Does each changed file make sense for this PR?

### 3. Check for Leftovers

Search for debug artifacts:
- `console.log` / `print` statements (non-intentional)
- `TODO` comments (legitimate ones OK, random ones not)
- Dead code, unused imports

### 4. Clean History

**Squash** if messy history. **Rebase** if already clean and logical.

### 5. Write PR Description

```markdown
## What
[One sentence]

## Why
[Problem this solves]

## How
[Approach taken]

## Testing
[How verified — specific commands and results]
```

### 6. Final Gate

- [ ] Tests pass in CI?
- [ ] Docs updated if needed?
- [ ] No secrets in code?
- [ ] Can you explain every change?
