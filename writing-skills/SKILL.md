---
name: superpowers:writing-skills
description: Use when creating new skills or editing existing ones.
---

# Writing Skills

## When to Create

**Create when:**
- Technique wasn't obvious and you'd reference it again
- Pattern applies broadly across projects
- You watched an agent fail without the skill

**Don't create for:**
- One-off solutions
- Standard practices everyone knows
- Project-specific stuff (put in project README or CLAUDE.md)

## Structure

```
skill-name/
  SKILL.md              # Main reference (only required file)
  supporting-file.*     # Only if needed
```

## SKILL.md Format

```yaml
---
name: skill-name-with-hyphens
description: Use when [specific triggering conditions]. 500 chars max.
---
```

**description:** Third person, starts with "Use when...", describes the TRIGGER not the workflow.

```yaml
# BAD — summarizes workflow
description: Use when executing plans - dispatches subagent per task with code review

# GOOD — just triggers
description: Use when executing implementation plans with independent tasks
```

## Testing

The TDD of skills:

1. Run baseline WITHOUT skill — document failures
2. Write skill addressing failures
3. Run WITH skill — verify compliance
4. Find holes → close → retest

## Rules

- Keep under 500 words (token-efficient)
- Include keywords for search
- Include common mistakes
- No fluff — every sentence teaches something
