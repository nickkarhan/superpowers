---
name: superpowers
description: Complete software development workflow. Use for any building task. Triggers sub-skills automatically.
---

# Superpowers - Development Workflow

> **Announce at start:** "Using superpowers workflow."

## The Flow

```
Task received → brainstorming → writing-plans → subagent-driven-development → finishing
```

## When to Use

**ANY time you're building something.** Features, fixes, experiments — doesn't matter. If it involves code, use this workflow.

## Sub-Skills (Auto-Triggered)

| Phase | Skill | When |
|-------|-------|------|
| Understanding | `superpowers:brainstorming` | Before anything else |
| Planning | `superpowers:writing-plans` | After understanding the goal |
| Executing | `superpowers:subagent-driven-development` | When you have a plan |
| Debugging | `superpowers:systematic-debugging` | When something breaks |
| Finishing | `superpowers:finishing-a-development-branch` | Before considering done |

## Core Principles

1. **TDD always** — Write failing test first, then code
2. **Bite-sized tasks** — 2-5 minutes each
3. **Two-stage review** — Spec compliance first, then code quality
4. **YAGNI** — Don't build what you don't need
5. **DRY** — Don't repeat yourself
6. **Frequent commits** — Small, atomic changes

## OpenClaw-Specific

- **Subagents:** Use `sessions_spawn` with the appropriate prompt
- **Plans:** Save to `docs/plans/YYYY-MM-DD-<feature>.md`
- **Worktrees:** Use git worktrees for isolated development
