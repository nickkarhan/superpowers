---
name: superpowers:test-driven-development
description: Use when implementing any feature or bugfix. Write failing test first.
---

# Test-Driven Development

## The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

This applies to Claude Code too. Every dispatch prompt includes TDD requirements.

## Red-Green-Refactor

### RED — Write Failing Test
One minimal test showing desired behavior. Clear name. One behavior per test.

### GREEN — Minimal Code
Simplest code to pass. Nothing more. No features, no refactoring.

### REFACTOR — Clean Up
After green only. Remove duplication, improve names, extract helpers. Keep tests green.

## Claude Code Prompt Template

Always include TDD in dispatch prompts:

```
[Task description]

Requirements:
- Write a failing test FIRST that describes the expected behavior
- Run it — confirm it fails for the right reason
- Write minimal code to make it pass
- Run again — confirm green
- Refactor if needed, keep green
- Commit
```

## When to Override

Sometimes TDD doesn't fit:
- Pure config changes (no behavior to test)
- UI layout (visual, not logical)
- Exploratory prototypes (explicitly labeled throwaway)

For everything else: test first, code second.

## Verification

Before marking a task done:
- [ ] Every function has a test
- [ ] Each test was seen to fail first
- [ ] Each failed for the expected reason
- [ ] Minimal code to pass
- [ ] All tests pass
- [ ] Edge cases covered
