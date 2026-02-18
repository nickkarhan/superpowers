---
name: superpowers:dispatching-parallel-agents
description: Use when facing 2+ independent tasks that can be worked on without shared state.
---

# Dispatching Parallel Agents

**Announce:** "Dispatching parallel agents for independent problems."

## When

Use when:
- 3+ test files failing with different root causes
- Multiple subsystems broken independently
- Each problem understood without context from others
- No shared state between investigations

Don't use when:
- Failures related (fix one might fix others)
- Need full system state
- Exploratory debugging
- Agents would interfere (same files)

## The Pattern

### 1. Identify Independent Domains

Group failures:
- File A tests: Subsystem X
- File B tests: Subsystem Y
- File C tests: Subsystem Z

### 2. Create Focused Agent Tasks

Each agent gets:
- **Specific scope:** One file or subsystem
- **Clear goal:** Make these tests pass
- **Constraints:** Don't change other code
- **Expected output:** Summary

### 3. Dispatch in Parallel

```
Agent 1 → Fix file A
Agent 2 → Fix file B
Agent 3 → Fix file C
```

### 4. Review and Integrate

- Read each summary
- Verify no conflicts
- Run full test suite

## Agent Prompt Structure

```markdown
Fix failing tests in file X:

1. Test name - expected behavior
2. Test name - expected behavior

Your task:
1. Read test file
2. Identify root cause
3. Fix

Return: Summary of what you found and fixed.
```

## Mistakes

- **Too broad:** "Fix all tests" → agent gets lost
- **No context:** "Fix race condition" → doesn't know where
- **No constraints:** Agent refactors everything
- **Vague output:** "Fix it" → don't know what changed

## Verification

1. Review each summary
2. Check for conflicts
3. Run full suite
4. Spot check
