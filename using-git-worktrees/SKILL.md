---
name: superpowers:using-git-worktrees
description: Use when starting feature work that needs isolation. Creates isolated git worktrees.
---

# Using Git Worktrees

**Announce:** "Using using-git-worktrees to set up an isolated workspace."

## Overview

Git worktrees = isolated workspaces sharing the same repo. Work on multiple branches simultaneously without switching.

## Directory Selection

### Priority:

1. **Check existing** → `.worktrees/` → `worktrees/`
2. **Check CLAUDE.md** → `grep -i "worktree.*director"`
3. **Ask user** if neither found

## Safety: Verify .gitignore

**Must verify directory is ignored before creating:**

```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**If NOT ignored:** Add to .gitignore, commit, then proceed.

## Creation Steps

### 1. Detect project name

```bash
project=$(basename "$(git rev-parse --show-toplevel)")
```

### 2. Create worktree

```bash
git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

### 3. Run project setup

```bash
# Auto-detect and run
npm install        # Node
cargo build        # Rust  
pip install -r requirements.txt  # Python
poetry install    # Python (pyproject.toml)
go mod download   # Go
```

### 4. Verify clean baseline

Run tests — must pass before starting work:

```bash
npm test || cargo test || pytest || go test ./...
```

**If tests fail:** Report, ask whether to proceed.

### 5. Report

```
Worktree ready at <path>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature>
```

## Red Flags

**Never:**
- Create worktree without verifying .gitignore (project-local)
- Skip baseline test verification
- Proceed with failing tests without asking
- Hardcode directory location

## Pairs With

- `superpowers:brainstorming` — after design approved
- `superpowers:subagent-driven-development` — before executing tasks
- `superpowers:finishing-a-development-branch` — cleanup after
