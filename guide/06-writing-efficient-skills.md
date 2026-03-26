# 6. Write Token-Efficient Skills from the Start

It's easier to write lean skills than to refactor bloated ones. Follow these patterns when creating new skills.

## The Template

A well-structured skill has 4 sections and stays under 1,500 tokens:

```markdown
---
name: my-skill
description: Use when [specific trigger]. [What it does in one sentence].
---

# [Skill Name]

[1-2 sentence role/purpose statement]

## Context Loading

On activation, read:
- `path/to/reference-file.md` — what this file contains
- `path/to/other-file.md` — what this file contains

## Process

1. Step one
2. Step two
3. If condition → step three
4. Step four

## Behavior Rules

### When [scenario A]:
- Do X
- Do Y

### When [scenario B]:
- Do Z
```

## Rules of Thumb

### 1. One sentence where one sentence works

**Bloated:** "When the user asks you to perform a deployment, you should first check the current deployment status by reading the deployment tracker, and then verify that no other deployments are currently in progress, because concurrent deployments can cause conflicts and downtime."

**Lean:** "Before deploying, check deployment status and verify no other deploys are running."

### 2. Reference files, don't embed data

If you have tables, inventories, procedures, or configurations, put them in a file and add a Context Loading path. The skill should say "read X for details" not contain the details.

### 3. Use step lists, not dot diagrams

Step lists convey process flows in ~75% fewer tokens than Graphviz dot syntax. Only use dot diagrams for genuinely complex branching that a flat list cannot represent.

### 4. Skip the example workflow

If your process section describes every step clearly, an example walkthrough is redundant. Only include an example if the process has subtle nuances that are easier to show than describe.

### 5. Keep rationalization tables short

If your skill needs a "don't skip this" table, 3-4 rows covering the most tempting rationalizations is enough. More rows just repeat the same message.

### 6. Don't duplicate what the description says

The `description` field in frontmatter is already loaded into the system prompt for skill matching. Don't repeat the same trigger conditions in the skill body.

### 7. Combine "never" and "always" lists

Instead of separate "Red Flags," "Common Mistakes," and "Never/Always" sections that all say similar things, pick one format and use it once.

## Token Budget Targets

| Skill Type | Target | Notes |
|------------|--------|-------|
| Domain agent (loads reference data) | 600-900 tokens | Mostly Context Loading paths + behavioral rules |
| Process skill (debugging, TDD) | 1,000-1,500 tokens | Process steps + key rules |
| Meta skill (using-superpowers) | 500-700 tokens | Routing logic only |

## Measuring Your Skill

After writing, check the token count:

```bash
words=$(wc -w < skills/my-skill/SKILL.md)
tokens=$((words * 13 / 10))
echo "$tokens estimated tokens"
```

If it's over your target, look for data that should be a reference file, redundant sections, or verbose explanations that could be compressed.
