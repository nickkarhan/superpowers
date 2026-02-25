---
name: superpowers:using-git-worktrees
description: Use when starting feature work that needs isolation. Creates isolated git worktrees.
---

# Using Git Worktrees

Isolated workspaces sharing the same repo. Work on multiple branches without switching.

## Setup

### 1. Pick worktree location

- Default: `<project-root>/.worktrees/`
- For temp/parallel work: `/tmp/<branch-name>`
- Check project's existing convention first

### 2. Verify .gitignore

```bash
git check-ignore -q .worktrees 2>/dev/null
```

If NOT ignored → add to `.gitignore`, commit, then proceed.

### 3. Create worktree

```bash
git worktree add -b feature/my-feature .worktrees/my-feature main
cd .worktrees/my-feature
```

### 4. Install dependencies

```bash
# Auto-detect
npm install        # Node
pip install -r requirements.txt  # Python
cargo build        # Rust
go mod download    # Go
```

### 5. Verify clean baseline

Run tests before starting. Must pass.

```bash
npm test || pytest || cargo test || go test ./...
```

If tests fail → report, ask whether to proceed.

## For Claude Code

When dispatching Claude Code to a worktree:

```bash
exec pty:true workdir:<worktree-path> background:true command:"claude 'Your task...'"
```

The `workdir` keeps Claude Code scoped to the worktree. It won't wander into the main workspace.

## Cleanup

```bash
git worktree remove .worktrees/my-feature
git branch -d feature/my-feature  # if merged
```

## Pairs With

- `dispatching-parallel-agents` — one worktree per parallel agent
- `subagent-driven-development` — isolate implementation from main
- `finishing-a-development-branch` — cleanup after merge
