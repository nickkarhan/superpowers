---
name: superpowers:requesting-code-review
description: Use when completing tasks or before merging. Request review to catch issues early.
---

# Requesting Code Review

## When

**Mandatory:**
- After completing a major feature
- Before merge to main
- After each task in subagent-driven-development

## How

### Option 1: Self-Review (default for small changes)

```bash
git diff main...HEAD
```

Review against the plan/requirements. Check spec compliance + code quality.

### Option 2: Claude Code Review (for complex changes)

```bash
REVIEW_DIR=$(mktemp -d) && git clone <project> $REVIEW_DIR
exec pty:true workdir:$REVIEW_DIR command:"claude 'Review the diff between main and HEAD.

Check for:
1. Spec compliance — does it match requirements?
2. Bugs and security issues
3. Missing tests or edge cases
4. Code smells and unnecessary complexity

Be specific: file:line for each issue.
Categorize: Critical / Important / Minor'"
```

### Option 3: Ask Nick

For architecture decisions, API design, or when unsure about direction.

## Acting on Feedback

- **Critical** → Fix immediately, re-review
- **Important** → Fix before proceeding
- **Minor** → Note for later or fix now if quick
- **Wrong** → Push back with reasoning
