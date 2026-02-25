---
name: superpowers
description: Complete software development workflow. Use for any building task. Triggers sub-skills automatically.
---

# Superpowers - Development Workflow

## The Flow

```
Task → brainstorming → writing-plans → delegate to Claude Code → review → finish
```

## Routing

| Task Type | Action |
|-----------|--------|
| One-line fix, config change | Just `edit` it directly. No ceremony. |
| Feature, bugfix, refactor | Claude Code via `coding-agent` skill |
| Heavy project (multi-phase) | Claude Code with `/gsd` commands |
| Multiple independent tasks | Parallel Claude Code sessions |
| Non-code (research, planning) | Handle directly, no agent needed |

## Sub-Skills

| Phase | Skill | When |
|-------|-------|------|
| Understanding | `superpowers:brainstorming` | Before anything else |
| Planning | `superpowers:writing-plans` | After understanding the goal |
| Executing | `superpowers:subagent-driven-development` | When you have a plan |
| Debugging | `superpowers:systematic-debugging` | When something breaks |
| Finishing | `superpowers:finishing-a-development-branch` | Before considering done |

## Core Principles

1. **Delegate coding** — Claude Code writes code, I orchestrate and review
2. **TDD always** — Failing test first, then code
3. **Bite-sized tasks** — One clear objective per agent dispatch
4. **Two-stage review** — Spec compliance, then code quality
5. **Verify before claiming done** — Run the command, read the output
6. **YAGNI / DRY** — Don't build what you don't need, don't repeat yourself

## Claude Code Integration

```bash
# Simple task — one-shot
exec pty:true workdir:<project> command:"claude 'Task description'"

# Heavy task — background
exec pty:true workdir:<project> background:true command:"claude 'Task description'"

# Heavy project — GSD workflow
exec pty:true workdir:<project> command:"claude '/gsd:new-project'"
```

## Workspace Paths

- Plans: `<project-root>/docs/plans/YYYY-MM-DD-<feature>.md`
- Worktrees: `<project-root>/.worktrees/` (verify in `.gitignore`)
- Our projects live in `~/` or are cloned to `/tmp/` for isolation

## Universal Red Flags

These apply across ALL sub-skills:

- "Should work now" → verify
- "I'll clean it up later" → do it now
- "Too simple to test" → test it anyway
- "I'm confident" → without evidence, that's nothing
- Performative agreement ("Great point!") → just fix the issue
- Skipping review because "it's simple" → that's when bugs hide
