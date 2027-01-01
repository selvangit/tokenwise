# TokenWise

**Get more real work out of every Claude usage limit.**

Most of a usage limit is not spent on hard work. It is spent on the wrong model for the job, instructions written for older models, context that gets re-read on every turn, and retry loops with no finish line.

TokenWise packages the fixes as a Claude Code plugin: guided setup, an audit, a memory cleanup, and the working habits that keep sessions cheap — model routing, cache discipline, plan-first work, verifiable finish lines, and labeled claims.

```
limit spent ≈ model price × tokens per turn × number of turns
```

Cut any factor and the whole product drops.

## Install (global)

In Claude Code:

```
/plugin marketplace add selvangit/tokenwise
/plugin install tokenwise@tokenwise
```

The plugin is then available in every project. To try it from a local clone instead:

```
git clone https://github.com/selvangit/tokenwise.git
claude --plugin-dir ./tokenwise
```

## What you get

### Commands

| Command | What it does |
|---|---|
| `/tokenwise:setup` | Guided setup for a project — audit, instruction cleanup, routing rules, scout agent, formatter hook, safe permissions, status line. Shows every file and waits for your yes at each step. |
| `/tokenwise:token-audit` | Read-only audit of how a project burns usage: keep / remove / shrink table for every instruction, plus your three biggest leaks. |
| `/tokenwise:prompt-audit` | Strips legacy prompt habits (ritual phrases, emphatic filler, contradictions) and replaces them with one-line definitions of done. |
| `/tokenwise:dream-pass` | End-of-day memory cleanup — compresses MEMORY.md under the 200-line loading limit, decisions and reasons kept, history moved to notes. |
| `/tokenwise:finish-line` | Turns a request into 3–6 observable success checks for your approval before any code is written. |
| `/tokenwise:prove-it` | Declares the verification method up front and runs it before anything is called done. |
| `/tokenwise:make-command` | Finds workflows you repeat across sessions and turns each into a one-word slash command. |
| `/tokenwise:wrap-up` | Ends a task with every claim labeled **measured / inferred / guessed**, each with its proof. Anything guessed is not done. |

### Agent

- **scout** — a read-only subagent on the cheapest model (Read / Grep / Glob only). It searches and reads in its own context and returns paths, line ranges, and one-line summaries, so bulk reading never lands in your main session.

### Skill

- **token-efficiency** — the full playbook Claude draws on when a session gets expensive: the routing table, prompt-cache rules, the memory wall, plan-first discipline, session hygiene, and parallel worktrees.

### Templates

- `templates/claude-md-block.md` — drop-in working rules for a project's CLAUDE.md.
- `templates/settings-snippet.json` — a formatter PostToolUse hook, pre-approved safe commands, and a status-line starter for `.claude/settings.json`.

## The short version

- **Route the model.** Cheap models for reading and searching, mid-tier by default, the top tier only for the hard tenth of the work. Low effort first; fast mode only for deadlines.
- Worked example: [Model routing, worked end to end](examples/model-routing-walkthrough.md) — tiers, escalation triggers, and a copy-paste routing prompt.
- Worked example: [TTFT vs TPOT — budget latency before you route](examples/ttft-vs-tpot-latency-budget.md) — why short answers and long answers want different models, with the crossover math.
- Worked example: [Effort levels have a budget too](examples/effort-level-budget.md) — match low/medium/high/xhigh/max to task uncertainty, and spend high effort on verification, not first drafts.
- Worked example: [Prompt caching — stable first, volatile last](examples/prompt-caching-prefix-budget.md) — the prefix rule, cache breakers, and break-even math for a repeated prompt opening.
- **Clean the context.** Stable content first, changing values last. Never switch models mid-session. Keep memory under 200 lines. Let subagents do the reading.
- Worked example: [MCP servers have a token budget too](examples/mcp-tool-budget.md) — audit connected servers, disable the unused, scope the rest.
- **Kill the retries.** Plan before editing. Define done as checks that can pass or fail. Verify with a real run. Label every claim.

## License

MIT
