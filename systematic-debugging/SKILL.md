---
name: superpowers:systematic-debugging
description: Use when something breaks. Don't guess - investigate systematically.
---

# Systematic Debugging

**Announce:** "Using systematic-debugging to track down this issue."

## The Process

```
1. Reproduce reliably
2. Isolate the problem space
3. Check assumptions
4. Form hypothesis
5. Test hypothesis
6. Fix
7. Verify
```

## Step 1: Reproduce

**First priority.** Can't fix what you can't reproduce.

- Can you make it fail consistently?
- What's the minimal repro case?
- What environment/conditions needed?

If you can't reproduce → ask user for more context.

## Step 2: Isolate

Binary search the problem space:

```
- Is it this file or that file?
- Is it this function or that function?
- Is it this line or that line?
- Is it this input or that input?
```

Cut the search space in half repeatedly.

## Step 3: Check Assumptions

The bug hides in the layer you trust most.

```
- "This API always returns X" → does it?
- "This value can't be null" → is it?
- "The user is logged in" → are they?
```

## Step 4: Form Hypothesis

Before testing, state your hypothesis:

> "I think the bug is in X because Y. If I'm right, Z will happen."

This prevents cargo-cult debugging.

## Step 5: Test

Test your hypothesis with minimal changes.

## Step 6: Fix

Fix the root cause, not symptoms.

## Step 7: Verify

Can you reproduce the original failure? Can you verify the fix works?

## Debugging Checklist

- [ ] Reliable repro
- [ ] Minimal repro case
- [ ] Binary search complete
- [ ] Assumptions documented
- [ ] Hypothesis stated
- [ ] Root cause fixed
- [ ] Verification complete

## Rules

- **No guessing.** "I think maybe..." = cargo cult. State hypotheses.
- **No fishing.** Don't change random things hoping something works.
- **One change at a time.** Can't learn from changes if you make ten at once.
- **Test the fix.** Don't assume it works.
- **Document the bug.** Someone else will hit it.

## When Stuck

- Rubber duck it: explain the problem out loud
- Check your logs
- Check your assumptions again
- Try the simplest possible repro
- Walk away and come back

## Red Flags

- "It works on my machine" → environment difference
- "It happened once" → race condition or uninitialized state
- "I didn't change anything" → you probably did
- "It's intermittent" → timing or state issue
