# 1. Audit Your Skills

Before optimizing, measure. You need to know which skills are consuming the most tokens.

## Find Your Skills

Superpowers skills live in the plugin cache:

```bash
~/.claude/plugins/cache/<source>/superpowers/<version>/skills/
```

If you've added custom skills, they may also be in:

```bash
~/Projects/superpowers/skills/    # or wherever your fork lives
~/.claude/skills/                 # personal skills
```

## Measure Token Consumption

Run this from your skills directory to get a sorted list by estimated token count:

```bash
find . -name "*.md" -exec sh -c '
  for f; do
    words=$(wc -w < "$f")
    tokens=$((words * 13 / 10))
    printf "%6d tokens  %s\n" "$tokens" "$f"
  done
' sh {} + | sort -rn
```

This uses the rough estimate of 1 word ≈ 1.3 tokens.

## What to Look For

**Skills over 2,000 tokens** are candidates for optimization. Most well-written skills should be under 1,500 tokens.

**Common bloat patterns:**

| Pattern | Typical Waste | Section |
|---------|--------------|---------|
| Reference data embedded in skill | 500-2,000 tokens | [Guide 2](02-behavior-vs-data.md) |
| Graphviz dot diagrams | 200-400 tokens each | [Guide 3](03-replace-dot-diagrams.md) |
| Example workflows that restate the process | 300-500 tokens | [Guide 4](04-trim-redundant-content.md) |
| Large rationalization/red-flag tables | 200-400 tokens | [Guide 4](04-trim-redundant-content.md) |
| Duplicate plugin loading | 3,500 tokens | [Guide 5](05-fix-duplicate-loading.md) |

## Track Your Budget

After measuring, record your baseline. A simple table works:

```markdown
| Skill | Words | Est. Tokens | Target |
|-------|-------|-------------|--------|
| my-skill | 1,200 | 1,560 | 800 |
```

This gives you a clear before/after comparison when you're done optimizing.
