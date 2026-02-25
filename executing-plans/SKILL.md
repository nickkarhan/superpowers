---
name: superpowers:executing-plans
description: Use when executing implementation plans in a separate session with review checkpoints.
---

# Executing Plans

For when I'm executing a plan step-by-step with review checkpoints from Nick.

## The Process

### Step 1: Load Plan
1. Read plan file
2. Review critically — questions or concerns? Raise before starting.
3. Create task checklist

### Step 2: Execute in Batches (3 tasks default)

Per task:
1. Dispatch to Claude Code (see `subagent-driven-development`)
2. Run verification
3. Mark complete

### Step 3: Checkpoint
After each batch:
- Show what was implemented
- Show verification output (tests, build)
- "Ready for feedback."

### Step 4: Continue or Adjust
Based on Nick's feedback:
- Apply changes → next batch
- Redirect → update plan first

### Step 5: Finish
All tasks done → `superpowers:finishing-a-development-branch`

## When to Stop

**STOP and ask when:**
- Blocker mid-batch
- Missing dependency not in plan
- Plan has gaps or contradictions
- Verification fails repeatedly (>2 attempts)

Ask rather than guess.
