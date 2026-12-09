---
description: Guided setup — apply the full TokenWise efficiency setup to this project, one approved file at a time
---

Set up this project to use Claude efficiently. Work through the steps below in order. **Show me each file's full contents before writing it, and wait for my yes at each step.** If a step would overwrite an existing file or setting, flag that first and ask how to merge.

1. **Audit first.** Run the token audit (see the token-audit command): read CLAUDE.md and report the keep / remove / shrink table. Do not change anything during the audit.
2. **CLAUDE.md.** Create or update CLAUDE.md with the working rules from the plugin's `templates/claude-md-block.md`: model routing (default mid-tier model, cheapest model for search and reading subagents, strongest model reserved for migrations, large refactors, and problems the next tier down already failed; start at low effort; fast mode only for a named task, off afterwards), context discipline, and turn discipline.
3. **Prompt cleanup.** Remove legacy instruction habits from CLAUDE.md — emphatic filler and rituals written for older models ("think step by step", "be maximally thorough", "double-check everything", all-caps ALWAYS/IMPORTANT lines). Replace them with a single line that states what "done" means for the task.
4. **Scout agent.** Install the read-only scout subagent (cheapest model, Read/Grep/Glob only) as `.claude/agents/scout.md` in this project, using the plugin's bundled agent as the template.
5. **Settings.** In `.claude/settings.json`, add a PostToolUse hook that runs the project's formatter after every Write/Edit, and pre-approve the safe everyday commands in permissions (build, test, `git status`, `git diff`). Detect the project's formatter and test/build commands from its config files; ask me if they are ambiguous.
6. **Status line.** Configure a one-line status line showing the current model, context tokens used, and plan usage percentage, so usage is visible on every turn.

Stop after each file and wait for my yes before moving on. When everything is done, summarize what changed and what each change saves.
