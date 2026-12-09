---
description: Strip legacy prompt habits from CLAUDE.md that cost tokens and make current models worse
---

Audit the instructions in this project's CLAUDE.md (and any file it references) for habits written for older models. Show me the proposed edits and wait for my yes before writing.

**Remove or rewrite:**
- Ritual phrases: "think step by step", "be extremely / maximally thorough", "double-check everything", "be maximally precise", "use a scratchpad".
- Emphatic filler: all-caps ALWAYS / NEVER / IMPORTANT lines, repeated restatements of the same rule, apologies and politeness padding.
- Contradictory pairs (for example "be brief" next to "explain everything in detail") — keep the one that matches how I actually work and delete the other.
- Step-by-step micro-instructions for routine work. Current models plan internally; prescribing every step adds tokens and can lower quality.

**Replace with goals, not rituals.** Where a block of instructions describes how to think, replace it with one line stating what done looks like, in the form:

`Goal: <the outcome>. Done = <the observable result>.`

Keep every rule that carries real project information: architecture facts, commands, conventions, constraints, and decisions. When in doubt about a line, list it separately and ask me instead of deleting it.

Finish with a summary: lines before → after, and the rules you kept untouched.
