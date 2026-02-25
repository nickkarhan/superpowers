---
name: superpowers:verification-before-completion
description: Use before claiming work is complete. Run verification commands first.
---

# Verification Before Completion

## The Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification command in this session, you cannot claim it passes.

## The Gate

```
1. IDENTIFY — What command proves this works?
2. RUN — Execute it fresh (not from cache/memory)
3. READ — Full output + exit code
4. VERIFY — Does output confirm the claim?
   YES → State claim WITH evidence
   NO  → State actual status with evidence
5. ONLY THEN — Make the claim
```

## Common Claims

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Fresh test output: 0 failures | Previous run, "should pass" |
| Build succeeds | Build output: exit 0 | "Logs look good" |
| Bug fixed | Original repro now passes | "Code changed" |
| Linter clean | Linter output: 0 errors | Partial check |

## Pattern

```
✅ [Run test] → [See: 34/34 pass] → "All 34 tests pass"
❌ "Should pass now" / "Looks correct" / "I'm confident"
```

## When

- Before ANY success/completion claim
- Before commit/PR
- Before moving to next task
- Before telling Nick something works
