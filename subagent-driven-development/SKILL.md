---
name: superpowers:subagent-driven-development
description: Execute implementation plans with Claude Code and two-stage review.
---

# Subagent-Driven Development

## The Process

```
1. Read plan, extract all tasks
2. Per task:
   a. Dispatch Claude Code to implement (TDD)
   b. Review spec compliance
   c. Review code quality
   d. Fix issues if needed
3. Final verification
4. finishing-a-development-branch
```

## Step 1: Extract Tasks

Read the plan file. Extract ALL tasks with full context. Create a checklist.

## Step 2: Per Task

### 2a. Dispatch Claude Code

```bash
exec pty:true workdir:<project> background:true command:"claude 'Task: [full task text + context]

Requirements:
- Write failing test first, then code
- Follow the plan exactly
- Write minimal code to pass the test
- Commit when done with a descriptive message
- Report: what you built, test results, any issues'"
```

Monitor with `process action:log sessionId:<id>`. Don't kill sessions for being slow.

### 2b. Spec Review

After Claude Code finishes, I review the diff myself:

```bash
exec command:"cd <project> && git diff HEAD~1 --stat && git diff HEAD~1"
```

Check against the plan:
- Does it meet all requirements?
- Did it add anything not in spec?
- Did it miss anything?

If issues → dispatch Claude Code to fix, re-review.

### 2c. Code Quality Review

After spec passes:
- Bugs, security issues, code smells?
- Missing edge case tests?
- Performance concerns?

For complex reviews, spawn Claude Code in a temp clone:

```bash
REVIEW_DIR=$(mktemp -d) && git clone <project> $REVIEW_DIR
exec pty:true workdir:$REVIEW_DIR command:"claude 'Review the last commit for bugs, security issues, and code smells. Be specific with file:line references.'"
```

### 2d. Mark Complete

After both reviews pass, check off the task. Move to next.

## Step 3: Final Verification

After all tasks:
- Run full test suite
- Verify all plan items complete
- Check for leftover debug code

## Step 4: Finishing

Invoke `superpowers:finishing-a-development-branch`

## Rules

- **Never skip reviews** — even for "simple" tasks
- **One task at a time** unless tasks are truly independent (then use `dispatching-parallel-agents`)
- **If Claude Code asks questions** — answer clearly before it proceeds
- **If a review finds issues** — fix and re-review, don't skip
