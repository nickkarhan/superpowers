---
name: superpowers:writing-plans
description: Use after brainstorming, before touching code. Creates implementation plans.
---

# Writing Plans

Write plans for Claude Code — an engineer who knows how to code but nothing about your project. Document everything: which files, what code, how to test.

**Save plans to:** `<project-root>/docs/plans/YYYY-MM-DD-<feature-name>.md`

## Plan Structure

```markdown
# [Feature Name] Implementation Plan

**Goal:** [One sentence]
**Architecture:** [2-3 sentences — approach]
**Tech Stack:** [Key technologies]

---

## Tasks

### Task 1: [Component Name]

**Files:**
- Create: `path/to/file.py`
- Modify: `path/to/existing.py:123-145`
- Test: `tests/path/to/test.py`

**Steps:**
1. Write failing test for [specific behavior]
2. Run test — expect FAIL
3. Write minimal code to pass
4. Run test — expect PASS
5. Commit

[Repeat for each task]
```

## Rules

- Exact file paths always
- Complete code in plan (not "add validation")
- Exact commands with expected output
- One task per TDD cycle
- Reference related tasks if dependencies exist
- Each task should be 2-5 minutes of work for Claude Code

## For Heavy Projects

If the plan has 10+ tasks or spans multiple phases:

```bash
exec pty:true workdir:<project> command:"claude '/gsd:new-project'"
# Then: /gsd:plan-phase 1, /gsd:execute-phase 1, etc.
```

GSD gives Claude Code its own project management — phases, milestones, roadmaps, verification.

## After Saving

Offer execution:

> "Plan saved. Execute with Claude Code, or use GSD for a heavier workflow?"

- **Simple plan** → `superpowers:subagent-driven-development`
- **Complex project** → GSD workflow in Claude Code
