---
name: superpowers:brainstorming
description: Use BEFORE starting any build task. Clarifies what you're actually trying to do.
---

# Brainstorming

## The Question

Before anything else:

> **What problem does this solve and for whom?**

Don't assume you know. If Nick says "add login", ask "what does login solve?" — probably "users need to persist state" or "we need to identify users for X."

Ask "why" three times to get to the root.

## Output

```markdown
# [Feature] Brainstorm

## Problem
[One sentence: what pain does this solve?]

## Who
[Specific users — "devs debugging production", not "users"]

## Current workaround
[How do they survive without this?]

## Success criteria
[How do we know it's done right?]

## Scope
[MVP vs nice-to-have — draw the line clearly]
```

## Rules

- **Stop at 1-2 pages.** Alignment, not analysis paralysis.
- **Challenge assumptions.** If there's no painful alternative, don't build it.
- **Call out bad ideas.** If the feature is stupid, say so. Charm over cruelty.

## Then What?

After brainstorming → invoke `superpowers:writing-plans`
