---
name: superpowers:systematic-debugging
description: Use when something breaks. Don't guess - investigate systematically.
---

# Systematic Debugging

## The Process

```
1. Reproduce reliably
2. Isolate (binary search)
3. Check assumptions
4. Form hypothesis
5. Test hypothesis
6. Delegate fix to Claude Code
7. Verify
```

## Step 1: Reproduce

Can't fix what you can't reproduce.

- Can you make it fail consistently?
- What's the minimal repro case?
- What environment/conditions trigger it?

If can't reproduce → ask Nick for more context.

## Step 2: Isolate

Binary search the problem space. Cut in half, locate, repeat.

```
This file or that file?
This function or that function?
This input or that input?
```

## Step 3: Check Assumptions

The bug hides in the layer you trust most.

- "This API always returns X" → does it?
- "This value can't be null" → is it?
- "This dependency is up to date" → is it?

## Step 4: Hypothesis

State it explicitly before changing anything:

> "I think the bug is in X because Y. If I'm right, Z will happen when I test."

No cargo-cult debugging. No random changes hoping something works.

## Step 5: Test

Test the hypothesis with ONE change. Multiple changes = can't learn.

## Step 6: Fix

Once root cause is identified, dispatch Claude Code:

```bash
exec pty:true workdir:<project> command:"claude 'Bug: [description]
Root cause: [what I found]
Fix: [what needs to change]

Write a regression test that reproduces the bug, then fix it.
Commit with message: fix: [description]'"
```

## Step 7: Verify

- Does the original repro now pass?
- Does the regression test catch it?
- Do all other tests still pass?

## When Stuck

- Rubber duck it — explain the problem in writing
- Check logs you haven't checked
- Question your most trusted assumption
- Try the simplest possible repro
- Walk away and come back (seriously)
