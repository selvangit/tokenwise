# TTFT vs TPOT: budget latency before you route

A model is slow twice, for two different reasons — and the fix for one
does nothing for the other.

- **TTFT (time to first token)** is set by *prefill*: reading your whole
  prompt before writing anything. Long context, big tool outputs, and
  re-sent instructions all tax TTFT. Prompt caching a stable prefix is
  the main lever.
- **TPOT (time per output token)** is set by *decode*: generating tokens
  one at a time. Output length is the main lever — a 500-token answer
  pays TPOT 500 times.

## The only formula you need

    total latency ≈ TTFT + (output tokens − 1) × TPOT

## Worked example (illustrative numbers — measure your own)

| | TTFT | TPOT |
|---|---|---|
| Model A (fast to start) | 0.4 s | 20 ms |
| Model B (fast to write) | 1.2 s | 8 ms |

- **Short answer, 50 tokens:** A = 0.4 + 49 × 0.020 = **1.38 s** ·
  B = 1.2 + 49 × 0.008 = **1.59 s** → A wins.
- **Long answer, 500 tokens:** A = 0.4 + 499 × 0.020 = **10.38 s** ·
  B = 1.2 + 499 × 0.008 = **5.19 s** → B wins by 2×.
- **Crossover:** the two lines meet at about **68 output tokens**.
  Below that, buy TTFT. Above that, buy TPOT.

"Which model is faster?" has no answer until you say how long the
answer is.

## Routing rules that follow

1. **Short, interactive steps** (classify, route, one-line checks):
   optimize TTFT — smaller prompt, cached prefix, fast-starting tier.
2. **Long generations** (code, reports, rewrites): optimize TPOT, and
   cap output tokens — the cap is usually worth more than the tier.
3. **Streaming changes perception, not math.** With streaming, TTFT is
   what the user *feels* as responsiveness; TPOT is what they feel as
   reading speed. Budget both separately.
4. **Batch/offline work:** TTFT barely matters. Throughput and price
   per token decide.
5. **Measure, don't quote.** Provider headline speeds mix prompt sizes
   and output lengths. Time your own workload: record TTFT, output
   tokens, and total time for 20 real calls, then compute your TPOT.

## Copy-paste prompt

Audit my last session for latency: for each step, estimate output
tokens, label it TTFT-bound or TPOT-bound using
`total ≈ TTFT + (tokens − 1) × TPOT`, and name the one change
(shorter prompt, cached prefix, output cap, different tier) that cuts
the most time. Label every number measured / inferred / guessed.
