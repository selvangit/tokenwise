# Model routing, worked end to end

Routing is not "use the cheap model more." It is assigning each step of a
job to the cheapest tier that can pass that step's check — and escalating
only on evidence, not on vibes.

## The four tiers

| Tier | Use it for | Escalate when |
|---|---|---|
| Scout (cheapest) | Search, read, summarize, classify | It cannot find the answer in the material it read |
| Default (mid) | Drafting, routine edits, tests, explanations | The same check fails twice |
| Deep (top) | Architecture, ambiguous debugging, final review | — (this is the ceiling; shrink the problem instead) |
| Human | Irreversible or outward-facing calls | Always — no tier substitutes |

## Worked example: "fix the flaky checkout test"

1. Scout: grep the repo for the test, its fixtures, and recent changes.
   Returns paths + line ranges only. (Bulk reading stays out of the main session.)
2. Default: form one hypothesis, write the smallest fix, run the test 5×.
3. Escalation trigger fires only if: the test still flakes after two
   distinct hypotheses, OR the fix touches payment/state code.
4. Deep: reviews the two failed hypotheses and the diff — a small,
   evidence-rich prompt, not the whole repo.
5. Finish line: 20 consecutive green runs + no change to production code
   paths outside the test's scope.

## Rules that keep routing honest

- Never switch models mid-session to "save money" — you pay to rebuild context.
- Every escalation carries evidence: what was tried, what check failed.
- If the top tier is stuck, the problem is underspecified. Shrink it; don't re-prompt louder.
- Label the outcome: measured / inferred / guessed. Guessed is not done.

## Copy-paste prompt

Route this job before starting: list each step, assign scout/default/deep/human,
name the check that proves each step, and state the exact evidence that would
escalate it one tier. Then execute step 1 only and report.
