# Superpowers Token Efficiency Guide

A practical guide to reducing token consumption in the [Superpowers](https://github.com/obra/superpowers) plugin for Claude Code.

Superpowers skills are powerful, but they load into your context window every time they activate. Bloated skills waste tokens on every conversation. This repo teaches you how to identify and fix the most common sources of waste.

## Who This Is For

Anyone using the Superpowers plugin for Claude Code who wants to:
- Reduce per-conversation token costs
- Keep skills focused and fast-loading
- Avoid common patterns that silently bloat context

## The Guide

| Section | What You'll Learn |
|---------|-------------------|
| [1. Audit Your Skills](guide/01-audit-your-skills.md) | How to measure token consumption across all your skills |
| [2. Separate Behavior from Data](guide/02-behavior-vs-data.md) | The #1 cause of skill bloat and how to fix it |
| [3. Replace Dot Diagrams](guide/03-replace-dot-diagrams.md) | Why Graphviz syntax wastes tokens and what to use instead |
| [4. Trim Redundant Content](guide/04-trim-redundant-content.md) | Example workflows, rationalization tables, and repeated instructions |
| [5. Fix Duplicate Plugin Loading](guide/05-fix-duplicate-loading.md) | How to check for and fix skills loading multiple times |
| [6. Write Token-Efficient Skills](guide/06-writing-efficient-skills.md) | Patterns for keeping new skills lean from the start |

## Quick Wins

If you're short on time, start here:

1. **Check for duplicate plugin sources** (5 min, saves ~3,500 tokens/conversation) — [Guide](guide/05-fix-duplicate-loading.md)
2. **Move reference data out of skills** (30 min, saves ~2,000+ tokens/skill) — [Guide](guide/02-behavior-vs-data.md)
3. **Replace dot diagrams with step lists** (10 min, saves ~200 tokens/diagram) — [Guide](guide/03-replace-dot-diagrams.md)

## How Tokens Add Up

Every time a skill activates, its entire content loads into your context window. The system prompt also includes the full skill list with descriptions. Here's a rough breakdown of where tokens go:

```
System prompt base                    ~2,000 tokens (fixed)
Skill list (names + descriptions)     ~1,500 tokens (scales with # of skills)
Each activated skill                  ~1,000-3,500 tokens (varies by skill)
Duplicate plugin sources              ~3,500 tokens (if misconfigured)
```

A single conversation that activates 3 skills can easily consume 10,000+ tokens before you've even started working.

## Contributing

Found another token optimization? Open a PR. Keep examples generic (no personal data or proprietary skill content).

## License

MIT
