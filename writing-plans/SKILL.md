---
name: superpowers:writing-plans
description: Use after brainstorming, before touching code. Creates implementation plans.
---

# Writing Plans

**Announce:** "Using writing-plans to create the implementation plan."

## Overview

Write plans for an engineer who knows how to code but nothing about your project. Document everything: which files, what code, how to test. DRY. YAGNI. TDD.

**Save plans to:** `docs/plans/YYYY-MM-DD-<feature-name>.md`

## Plan Header

Every plan starts with:

```markdown
# [Feature Name] Implementation Plan

**Goal:** [One sentence - what does this build?]

**Architecture:** [2-3 sentences - approach]

**Tech Stack:** [Key technologies]

---

## Tasks

[Tasks listed below]
```

## Task Structure

Each task = one action (2-5 min):

```markdown
### Task N: [Component Name]

**Files:**
- Create: `path/to/file.py`
- Modify: `path/to/existing.py:123-145`
- Test: `tests/path/to/test.py`

**Step 1: Write failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

**Step 2: Run test - expect FAIL**

**Step 3: Write minimal code**

**Step 4: Run test - expect PASS**

**Step 5: Commit**
```

## Rules

- Exact file paths always
- Complete code in plan (not "add validation")
- Exact commands with expected output
- One task per TDD cycle
- Reference related tasks if dependencies exist

## After Saving

Offer execution:

> "Plan saved to `docs/plans/<filename>.md`. Execute with subagent-driven-development?"

**If yes:** Invoke `superpowers:subagent-driven-development`

**If no:** Wait for user to request execution
