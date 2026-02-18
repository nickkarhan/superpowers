---
name: superpowers:requesting-code-review
description: Use when completing tasks or before merging. Request review to catch issues early.
---

# Requesting Code Review

**Announce:** "Requesting code review."

## When

**Mandatory:**
- After each task in
- After completing major feature
- Before merge to main subagent-driven development

**Optional:**
- When stuck (fresh perspective)
- Before refactoring

## How

**1. Get git SHAs:**
```bash
BASE_SHA=$(git rev-parse HEAD~1)
HEAD_SHA=$(git rev-parse HEAD)
```

**2. Dispatch reviewer subagent:**

Include:
- What was implemented
- What it should do (plan/requirements)
- BASE_SHA and HEAD_SHA
- Brief summary

**3. Act on feedback:**
- **Critical:** Fix immediately
- **Important:** Fix before proceeding
- **Minor:** Note for later
- **Wrong:** Push back with reasoning

## Pattern

```
[Task complete]

[Get SHAs]
[Dispatch reviewer subagent]

Reviewer: "Issues: Important - missing X"

[Fix X]
[Continue]
```

## Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
