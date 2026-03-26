# 5. Fix Duplicate Plugin Loading

This is the fastest win: 5 minutes of work, ~3,500 tokens saved every conversation.

## The Problem

If you have Superpowers installed from multiple sources, every skill gets registered twice. The system prompt includes the full skill list with descriptions, and `using-superpowers` gets embedded multiple times. This can waste 3,000-4,000 tokens per conversation before you've done anything.

## How to Check

Open your Claude Code settings:

```bash
cat ~/.claude/settings.json
```

Look at the `enabledPlugins` section:

```json
{
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true,
    "superpowers@superpowers-marketplace": true    // <-- DUPLICATE
  }
}
```

If you see `superpowers` enabled from more than one source, you have duplicates.

You can also check the plugin cache to see what versions are installed from each source:

```bash
ls ~/.claude/plugins/cache/claude-plugins-official/superpowers/
ls ~/.claude/plugins/cache/superpowers-marketplace/superpowers/
```

## How to Fix

Keep the source with the latest version, disable the other:

```json
{
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true,
    "superpowers@superpowers-marketplace": false
  }
}
```

Edit `~/.claude/settings.json` directly, or use:

```bash
claude config set enabledPlugins.superpowers@superpowers-marketplace false
```

## How to Verify

Start a new Claude Code session. The skill list in the system prompt should show each skill exactly once. If you were seeing duplicates before (e.g., `brainstorming` appearing twice), they should be gone.

## Common Scenarios

**You installed from the marketplace, then it was added to the official registry:** Both sources are enabled. Disable the marketplace copy (official is usually newer).

**You forked superpowers and also have it installed from a registry:** If you're developing skills in your fork, you may want to keep both. But be aware of the token cost. Consider disabling the registry copy while developing and re-enabling for production use.
