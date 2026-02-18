---
name: superpowers:test-driven-development
description: Use when implementing any feature or bugfix. Write failing test first.
---

# Test-Driven Development (TDD)

**Announce:** "Using TDD for this implementation."

## The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Write code before test? Delete it. Start over.

## Red-Green-Refactor

### RED - Write Failing Test

Write one minimal test showing desired behavior.

```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = async () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```

**Requirements:**
- One behavior
- Clear name (describes what should happen)
- Real code (no mocks unless unavoidable)

### GREEN - Minimal Code

Write simplest code to pass the test. Nothing more.

```typescript
async function retryOperation(fn) {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
}
```

Don't add features. Don't refactor. Just pass the test.

### REFACTOR - Clean Up

After green only:
- Remove duplication
- Improve names
- Extract helpers

Keep tests green. Don't add behavior.

## Rationalizations = STOP

| Thought | Reality |
|---------|---------|
| "Too simple to test" | Simple code breaks. 30 sec to test. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Manually tested" | Ad-hoc, no record, can't re-run. |
| "Deleting is wasteful" | Sunk cost. Keep unverified code = technical debt. |
| "TDD is dogmatic" | TDD catches bugs before commit = faster. |

## When Stuck

- Don't know how to test → Write wished-for API
- Test too complicated → Design too complicated
- Must mock everything → Code too coupled

## Verification

Before done:
- [ ] Every function has a test
- [ ] Watched each test fail first
- [ ] Each failed for expected reason
- [ ] Minimal code to pass
- [ ] All tests pass
- [ ] Edge cases covered
