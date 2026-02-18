---
name: superpowers:verification-before-completion
description: Use before claiming work is complete. Run verification commands first.
---

# Verification Before Completion

**Announce:** "Verifying before claiming completion."

## The Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification command in this session, you cannot claim it passes.

## The Gate

```
BEFORE claiming success:

1. IDENTIFY: What command proves this?
2. RUN: Execute it fresh
3. READ: Full output + exit code
4. VERIFY: Does output confirm claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim
```

## Common Claims

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Test output: 0 failures | Previous run, "should pass" |
| Build succeeds | Build: exit 0 | Logs look good |
| Bug fixed | Original repro now passes | Code changed |
| Linter clean | Linter: 0 errors | Partial check |

## Red Flags

- "Should work now"
- "Probably fine"
- "Looks correct"
- "I'm confident"
- Any success claim without running verification

## Rationalizations = STOP

- "Just this once" — no exceptions
- "I'm tired" — exhaustion ≠ excuse
- "Agent said success" — verify independently
- "Partial check is enough" — proves nothing

## Pattern

```
✅ [Run test] [See: 34/34 pass] "All tests pass"
❌ "Should pass now" / "Looks correct"
```

## When

- Before ANY success/completion claim
- Before commit/PR
- Before moving to next task
- Before expressing satisfaction

Run the command. Read the output. THEN claim.
