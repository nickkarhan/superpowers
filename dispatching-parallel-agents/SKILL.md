---
name: superpowers:dispatching-parallel-agents
description: Use when facing 2+ independent tasks that can be worked on without shared state.
---

# Dispatching Parallel Agents

## When

Use when:
- 3+ independent problems (different subsystems, different files)
- No shared state between tasks
- Each task is self-contained with clear success criteria

Don't use when:
- Failures might be related (fix one → fixes others)
- Agents would edit the same files
- Need full system context to debug
- Exploratory work (investigate first, then parallelize)

## The Pattern

### 1. Identify Independent Domains

Group by subsystem/file/concern. If they touch the same code, they're not independent.

### 2. Dispatch Claude Code Sessions

```bash
# Create worktrees for isolation
git worktree add -b fix/issue-A /tmp/issue-A main
git worktree add -b fix/issue-B /tmp/issue-B main

# Launch parallel Claude Code sessions
exec pty:true workdir:/tmp/issue-A background:true command:"claude 'Fix [specific problem A].
- Write a failing test first
- Fix the issue with minimal changes
- Run tests, commit when green
- Report: what you found, what you fixed, test results'"

exec pty:true workdir:/tmp/issue-B background:true command:"claude 'Fix [specific problem B].
- Write a failing test first
- Fix the issue with minimal changes
- Run tests, commit when green
- Report: what you found, what you fixed, test results'"
```

### 3. Monitor

```bash
process action:list   # See all running sessions
process action:log sessionId:<id>  # Check progress
```

### 4. Review and Integrate

- Read each agent's output
- Check for conflicts between branches
- Run full test suite after merging
- Clean up worktrees

## Prompt Rules

- **Specific scope** — one file or subsystem per agent
- **Clear goal** — "make these tests pass" not "fix things"
- **Constraints** — "don't change code outside X"
- **Expected output** — "report what you found and fixed"
