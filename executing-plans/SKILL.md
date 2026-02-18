---
name: superpowers:executing-plans
description: Use when executing implementation plans in a separate session with review checkpoints.
---

# Executing Plans

**Announce:** "Using executing-plans to implement this plan."

## The Process

### Step 1: Load and Review Plan
1. Read plan file
2. Review critically - questions or concerns?
3. If concerns: Raise before starting
4. If good: Create todo list, proceed

### Step 2: Execute Batch
**Default: First 3 tasks**

For each task:
1. Mark in_progress
2. Follow steps exactly
3. Run verifications
4. Mark completed

### Step 3: Report
When batch complete:
- Show what was implemented
- Show verification output
- "Ready for feedback."

### Step 4: Continue
Based on feedback:
- Apply changes if needed
- Execute next batch

### Step 5: Finish
After all done:
- Use `superpowers:finishing-a-development-branch`

## When to Stop

**STOP when:**
- Blocker mid-batch
- Missing dependency
- Plan has gaps
- Verification fails repeatedly

**Ask for clarification rather than guessing.**

## Integration

- `superpowers:using-git-worktrees` - before starting
- `superpowers:writing-plans` - creates plan
- `superpowers:finishing-a-development-branch` - after all done
