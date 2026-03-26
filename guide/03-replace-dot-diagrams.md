# 3. Replace Dot Diagrams with Step Lists

Several built-in superpowers skills use Graphviz `dot` syntax for process flows. This syntax is verbose and wastes tokens.

## The Problem

A dot diagram uses ~2.5x more tokens than an equivalent numbered step list to convey the same information.

## Example

### Dot diagram (~300 tokens):

```dot
digraph process {
    "User message received" [shape=doublecircle];
    "Might any skill apply?" [shape=diamond];
    "Invoke Skill tool" [shape=box];
    "Announce usage" [shape=box];
    "Has checklist?" [shape=diamond];
    "Create TodoWrite" [shape=box];
    "Follow skill" [shape=box];
    "Respond" [shape=doublecircle];

    "User message received" -> "Might any skill apply?";
    "Might any skill apply?" -> "Invoke Skill tool" [label="yes"];
    "Might any skill apply?" -> "Respond" [label="no"];
    "Invoke Skill tool" -> "Announce usage";
    "Announce usage" -> "Has checklist?";
    "Has checklist?" -> "Create TodoWrite" [label="yes"];
    "Has checklist?" -> "Follow skill" [label="no"];
    "Create TodoWrite" -> "Follow skill";
}
```

### Step list (~80 tokens):

```
1. User message received → might any skill apply?
2. If yes → invoke Skill tool → announce "Using [skill] to [purpose]"
3. If skill has checklist → create TodoWrite per item
4. Follow skill exactly
```

Same information, ~75% fewer tokens.

## When to Use Each Format

**Use step lists when:** the flow is mostly linear with a few decision points. This covers 90% of skill process flows.

**Use dot diagrams when:** the flow has complex branching where multiple paths reconverge, and a flat list genuinely cannot represent it clearly. This is rare.

## How to Convert

1. Find dot diagrams in your skills (search for ` ```dot `)
2. Trace the flow from start to end
3. Write it as numbered steps with arrows (→) for flow and "If X → Y" for branches
4. Delete the dot block

## Skills That Commonly Have Dot Diagrams

Check these in your superpowers installation:
- `brainstorming/SKILL.md`
- `subagent-driven-development/SKILL.md`
- `using-superpowers/SKILL.md`
