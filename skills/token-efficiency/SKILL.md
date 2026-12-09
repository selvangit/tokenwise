---
name: token-efficiency
description: Use when a Claude Code session feels expensive, usage limits run out early, context keeps getting re-read, or the user asks how to save tokens, cut cost, route models, manage context, or stretch a plan limit. Covers model routing, prompt-cache discipline, memory hygiene, and turn discipline.
---

# Token Efficiency

Usage is spent by one equation:

```
limit spent ≈ model price × tokens per turn × number of turns
```

The factors multiply, so a session that gets all three wrong can cost ten times a session that gets them right. Most of a limit is not spent on hard work — it is spent on the wrong model for the job, instructions written for older models, memory nobody reads, and retry loops with no finish line. Work the three factors:

## 1. Model price — route every task

- **Cheapest tier** — classify, summarize, search, and read files. Ideal as subagents.
- **Mid tier** — the everyday default: features, fixes, review, docs, tests.
- **Strong tier** — multi-file changes, long agent runs, production-critical code.
- **Top tier** — migrations, large refactors, hard research, and the problem the strong tier already failed on. Reserve it for the hard tenth of the work.

Rules:

- Start at **low effort**. A strong model at low effort usually beats a weak model at high effort, for less. Step effort up only when the task demands it.
- **Fast mode is for deadlines.** It roughly doubles the price for speed. Turn it on for a named task, off when the task ends. Never leave it as the default.
- Put the routing rule where it persists — in the project instructions — so escalation to a pricier model is a deliberate choice, not a drift.

## 2. Tokens per turn — stop re-reading what does not matter

Everything in context is re-read on every turn: project instructions, memory, the conversation so far, tool results, every file opened.

- **Keep the prompt cache warm.** Repeated context is served from cache at a fraction of the price, but only while the start of the prompt stays identical. Put stable content first and changing values last; never put dates or timestamps at the top. Do not switch models mid-session — each model keeps its own cache, so a switch re-reads everything. Finish the current step before a break; the cache expires during pauses.
- **Keep instructions lean.** Every line of project instructions is re-read forever. Delete legacy rituals written for older models ("think step by step", "be maximally thorough", emphatic ALWAYS/IMPORTANT filler): on current models they cost more and can make output worse. Replace blocks of how-to-think with one line stating what done means.
- **Mind the memory wall.** Only the first ~200 lines of the memory file are loaded. Compress it regularly: decisions and their reasons, open questions, next steps — move the rest to a note and leave a pointer.
- **Delegate the reading.** Files read in the main session stay in its context and are billed on every later turn. Send searching and reading to a cheap subagent; it works in its own context and returns only the answer.

## 3. Number of turns — kill the retries

- **Plan first.** A wrong first attempt costs the attempt, the correction, and the second attempt. A reviewed plan costs a fraction of that. No edits before the plan is approved on anything non-trivial.
- **Give a finish line, not steps.** Turn the request into 3–6 observable checks (a test, a command, a number, a state) and get them approved. If a check fails, the task is not done — say what is missing instead of declaring success.
- **Verify with a real run.** A test suite, a command, the app itself. Unverified work makes the user the test harness, and every "still broken" is another full-priced pass.
- **Label every claim.** End tasks with each claim marked **measured** (observed directly), **inferred** (deduced, not checked), or **guessed** (unchecked — not done), with its proof.
- **Turn repeats into slash commands.** Any workflow typed twice should be saved once and run in one word, with consistent results.

## Session hygiene

- **One task per session.** A chat that covers three tasks carries all three into every turn. Clear context between tasks; compact at a natural break inside a task, specifying what to keep (decisions, file paths touched, failing tests, next steps) — and compact while the cache is warm, right after a step finishes.
- **Run parallel small sessions** (for example in separate git worktrees) instead of one giant chat. Ten small sessions cost less than one huge one, because none drags the others' history.
- **Fix boring failures with settings, not prompts.** A formatter hook after every edit stops style retries; pre-approving safe commands (build, test, git status, git diff) stops permission stalls.
- **Watch the meter.** Check usage and context fill regularly, and keep a status line showing model, context tokens, and plan usage so the cost of the current session is always visible.
- **Abandon sunk sessions.** If a session goes sideways, starting fresh is cheaper than repairing it.

## The mindset

A bigger plan raises the ceiling, not the efficiency — sloppy habits burn a large limit in a week just as they burn a small one in a day. Route the model, clean the context, kill the retries, and save the strongest model for the work only it can do.
