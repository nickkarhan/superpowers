---
name: superpowers:brainstorming
description: Use BEFORE starting any build task. Clarifies what you're actually trying to dostorming

**Ann.
---

# Brainounce:** "Using brainstorming to understand what we're building."

## The Question

Before anything else, answer:

> **What problem does this solve and for whom?**

Don't assume you know. Ask the user. If they say "add login", ask "what does login solve?" — probably "users need to persist state" or "we need to identify users for X feature".

## Output

After brainstorming, produce:

```markdown
# [Feature] Brainstorm

## Problem
[One sentence: what pain does this solve?]

## Who
[Who experiences this pain?]

## Current workaround
[How do they survive without this?]

## Success criteria
[How do we know it's done right?]

## Scope
[MVP vs nice-to-have]
```

## Rules

- **Stop at 1-2 pages.** Brainstorming is for alignment, not analysis paralysis.
- **Challenge assumptions.** "Why"追问 thrice.
- **Identify the painful alternative.** If there's no pain, don't build it.
- **Name users explicitly.** "Users" is not a persona. "Devs debugging production" is.
- **Call out dumb ideas.** If the feature is stupid, say so. Charm over cruelty.

## Then What?

After brainstorming completes → invoke `superpowers:writing-plans`
