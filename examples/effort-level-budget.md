# Effort levels have a budget too

Model routing decides *which* model does the work. Effort decides *how much work*
that model does before it calls the task finished: thinking, reading, tool calls,
and self-checking. Both multiply the same bill:

```
limit spent ≈ model price × tokens per turn × number of turns
```

Turning effort to maximum on every task feels like diligence. Usually it is just
paying for re-checks of work that was already right. In Anthropic's FrontierCode
results cited in the companion write-up, the top effort setting scored the same
as the default on one coding test at roughly nine times the cost per run.
Higher effort earns its keep where uncertainty is real — ambiguous specs, weak
tests, unattended runs — not on clear, well-specified work.

## Match the level to the task

| Level | Use it for | Example |
|---|---|---|
| `low` | Quick work you will review immediately | Rename a function, sketch an approach, edit copy |
| `medium` | Everyday engineering with a clear scope | Add an endpoint with tests |
| `high` | Edge cases likely, or a result that needs checking | Fix a race condition, a payment flow, a migration |
| `xhigh` | Long, hard tasks where `high` came up short | Untangle a failure across several services |
| `max` | A hard problem the model works through alone | Search a codebase for security flaws |

## The TokenWise rule

1. **Start at the default.** Escalate only when the task shows ambiguity,
   failing checks, or a cost of being wrong that dwarfs the token bill.
2. **Spend high effort on verification, not first drafts.** A cheap draft plus
   an expensive check beats an expensive draft nobody re-reads.
3. **Change effort at task boundaries, not mid-session.** Switching settings
   mid-task breaks cache discipline the same way switching models does.
4. **Remember it is per-model.** A level saved for one model does not carry to
   the next; re-check after every model upgrade.
5. **Label the claim.** If you cannot point to a check that passed, more effort
   bought confidence, not evidence.

## Copy-paste prompt

```
Before starting, state: (1) the effort level you recommend for this task and
why, (2) what would make you escalate one level, and (3) the check that will
prove the result. Default to medium; escalate for verification, not drafting.
```
