---
name: superpowers:writing-skills
description: Use when creating new skills or editing existing ones.
---

# Writing Skills

**Announce:** "Creating a new skill."

## TDD for Skills

| TDD | Skill Creation |
|-----|----------------|
| Test | Pressure scenario with subagent |
| Production code | Skill document |
| Test fails | Agent violates without skill |
| Test passes | Agent complies with skill |

**If you didn't watch agent fail without skill, you don't know if skill teaches right thing.**

## When to Create

**Create when:**
- Technique wasn't obvious
- You'd reference again
- Pattern applies broadly

**Don't create for:**
- One-off solutions
- Standard practices
- Project-specific (put in CLAUDE.md)

## Structure

```
skill-name/
  SKILL.md              # Main reference
  supporting-file.*     # Only if needed
```

## SKILL.md Format

```yaml
---
name: skill-name-with-hyphens
description: Use when [specific triggering conditions]
---
```

**name:** letters, numbers, hyphens only
**description:** Third person, starts with "Use when...", 500 chars max

## Description Rules

**DO:**
- Use concrete triggers and symptoms
- Describe the *problem* not language-specific symptoms
- Technology-agnostic unless skill IS tech-specific

**DON'T:**
- Summarize workflow (agents follow description instead of reading skill)
- First person
- Too abstract

```yaml
# BAD - summarizes workflow
description: Use when executing plans - dispatches subagent per task with code review

# GOOD - just triggers
description: Use when executing implementation plans with independent tasks in current session
```

## Testing Skills

### Discipline Skills (TDD, verification)

Test with pressure scenarios:
- Academic questions
- Under stress
- Combined pressures (time + sunk cost)

### Technique Skills

Test with:
- Application scenarios
- Edge cases
- Missing information

### Reference Skills

Test with:
- Retrieval scenarios
- Can they find and apply?

## Red Flags

| Excuse | Reality |
|--------|---------|
| "Obviously clear" | Test anyway |
| "Just a reference" | Can have gaps |
| "Testing is overkill" | Untested = issues |
| "No time" | More time fixing later |

## Iron Law

```
NO SKILL WITHOUT FAILING TEST FIRST
```

## Checklist

- [ ] Run baseline WITHOUT skill
- [ ] Document failures
- [ ] Write skill addressing failures
- [ ] Run WITH skill - verify compliance
- [ ] Find new holes → close → retest
- [ ] Token efficient (<500 words)
- [ ] Keywords for search
- [ ] Common mistakes section
