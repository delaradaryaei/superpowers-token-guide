# 4. Trim Redundant Content

Skills often contain sections that repeat information already covered elsewhere in the same skill. These are easy wins.

## Example Workflows

Some skills include a long example walkthrough that restates the process description with mock dialogue. If your process section already describes every step clearly, the example adds tokens without adding clarity.

**Before:**

```markdown
## The Process
1. Dispatch implementer subagent
2. If questions, answer and re-dispatch
3. Implementer codes, tests, commits
4. Dispatch spec reviewer
5. If issues, fix and re-review
6. Dispatch code quality reviewer
7. Mark task complete

## Example Workflow    <-- THIS IS REDUNDANT

You: I'm executing the plan.

[Read plan, extract tasks, create TodoWrite]

Task 1: Hook installation

[Dispatch implementer]
Implementer: "Should the hook be user or system level?"
You: "User level"
Implementer: "Implementing..." [later] "Done, 5/5 tests passing"

[Dispatch spec reviewer]
Reviewer: ✅ Spec compliant

[Dispatch code quality reviewer]
Reviewer: ✅ Approved

[Mark Task 1 complete]

Task 2: Recovery modes
... (another 40 lines repeating the same pattern)
```

**After:** Delete the example section entirely. The process section is sufficient.

**Savings:** 300-500 tokens per example workflow removed.

## Rationalization Tables

Many discipline skills include tables listing thoughts like "I should skip the process because..." paired with rebuttals. These reinforce the skill's core rule, but large tables (10+ rows) often make the same point repeatedly.

**Before (12 rows):**

```markdown
| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Check for skills. |
| "I need more context first" | Skill check comes BEFORE context. |
| "Let me explore the codebase" | Skills tell you HOW to explore. |
| "I can check git quickly" | Check for skills. |
| "Let me gather information" | Skills tell you HOW to gather. |
| "This doesn't need a skill" | If a skill exists, use it. |
| "I remember this skill" | Skills evolve. Read current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing" | Check BEFORE doing anything. |
| "This feels productive" | Undisciplined action wastes time. |
| "I know what that means" | Knowing ≠ using. Invoke it. |
```

**After (4 rows, same effect):**

```markdown
| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
```

The 4 remaining rows cover the key rationalizations. The other 8 were variations of "check for skills" in different words.

**Savings:** ~200 tokens per table trimmed.

## Repeated "Never/Always" Lists

Some skills have a "Red Flags" section, a "Common Mistakes" section, AND a "Never/Always" list that all say the same things. Pick one format and remove the others.

## How to Identify Redundancy

Read through your skill and ask for each section:
1. Does this say something the process section already covers?
2. Could I remove this and the agent would still behave correctly?
3. Am I making the same point in multiple formats (list, table, example)?

If yes to any of these, trim it.
