## How to work in this project

### Model
- Default to the mid-tier model for everyday work.
- Use cheapest-tier subagents for search, reading, and summarizing.
- Use the strong tier for multi-file changes, long agent runs, and production-critical code.
- Reserve the top tier for migrations, large refactors, hard research, and the problem the strong tier already failed on. Ask before escalating.
- Start on low effort. Step up only when the task needs it.
- Fast mode only for a named task with a deadline. Turn it off afterwards.

### Context
- Stable rules first, changing values last. No dates or timestamps at the top of files that get loaded every turn.
- Do not switch models mid-session.
- Compact at a natural break. Start a new session for a new task.
- Send reading to a subagent; keep bulk file contents out of the main session.
- Keep this file short — every line is re-read on every turn.

### Turns
- Plan before editing on anything non-trivial. Get the plan approved.
- Give success criteria, not steps. A task is done when its checks pass, not when the code is written.
- Verify with a real run — a test, a command, the app — before saying done.
- End tasks with claims labeled measured / inferred / guessed, each with its proof.
- Turn any repeated workflow into a slash command.
