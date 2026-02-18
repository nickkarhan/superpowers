---
name: superpowers:subagent-driven-development
description: Execute implementation plans with subagents and two-stage review.
---

# Subagent-Driven Development

**Announce:** "Using subagent-driven-development to execute the plan."

## The Process

```
1. Read plan, extract all tasks
2. Per task:
   a. Dispatch implementer subagent
   b. Spec reviewer reviews (spec compliance)
   c. Code quality reviewer reviews
   d. Fix any issues, re-review
3. Final review
4. finishing-a-development-branch
```

## Step 1: Extract Tasks

Read the plan file once. Extract ALL tasks with full text + context. Create todo list.

## Step 2: Per Task

### 2a. Implementer Subagent

Use `sessions_spawn`:

```
Task: [full task text + context]

Requirements:
- TDD: Write failing test first
- Follow the plan exactly
- Write minimal code to pass test
- Self-review before returning
- Commit when done
- Report: what you built, test results, any issues found
```

### 2b. Spec Review

Dispatch reviewer subagent. Prompt:

```
Review the implementation for SPEC COMPLIANCE only.

Spec says:
[relevant spec text]

Did the implementation:
- Meet all requirements?
- Add anything not in spec?
- Miss anything in spec?

Reply:
✅ Spec compliant, OR
❌ Issues: [list what's wrong]
```

**If issues:** Send back to implementer for fixes → re-review

### 2c. Code Quality Review

After spec approved. Prompt:

```
Review the code for QUALITY (not spec compliance - that passed).

Look for:
- Bugs
- Security issues
- Code smells
- Missing tests
- Performance issues

Reply:
✅ Approved, OR
❌ Issues: [list with file:line]
```

**If issues:** Send back to implementer → re-review

### 2d. Mark Complete

After both reviews pass, mark task complete.

## Step 3: Final Review

After all tasks complete:

```
Review the ENTIRE implementation:

1. All tasks complete?
2. All tests passing?
3. Ready to merge?
4. Any leftover issues?
```

## Step 4: Finishing

Invoke `superpowers:finishing-a-development-branch`

## Red Flags

**Never:**
- Skip reviews
- Start coding without a plan
- Multi-task with parallel subagents
- Skip TDD
- Proceed with unfixed issues

**If subagent asks questions:**
- Answer clearly before they proceed

**If reviewer finds issues:**
- Fix → re-review, don't skip
