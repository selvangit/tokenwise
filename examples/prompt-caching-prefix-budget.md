# Prompt caching: stable first, volatile last

Most agent requests resend the same opening every time: system instructions, tool definitions, retrieved documents, history — then a few hundred genuinely new tokens. Prompt caching lets the provider reuse the processed form of that repeated opening (the prefix) instead of charging full input price for it on every request.

## The one rule: the prefix rule

The match is exact, token for token, from token one up to the cache point. One changed token invalidates the cache for everything after it. So layout is the whole game:

```
[ stable: system instructions          ]  <- cacheable
[ stable: tool definitions             ]  <- cacheable
[ stable: reference documents          ]  <- cacheable
[ semi-stable: conversation history    ]  <- cacheable while unchanged
[ volatile: timestamp, user message,   ]  <- always last, never cached
[           per-request IDs, results   ]
```

## Cache breakers (check these first)

- A timestamp, date, or request ID near the top of the prompt.
- Tool definitions reordered, added, or removed between calls.
- Retrieved documents injected before the stable instructions.
- Per-user personalization spliced into the system prompt.
- Switching models or effort levels mid-task.
- Whitespace or formatting regenerated differently each call.

## Break-even math (illustrative ratios)

Typical pricing shape: a cache write costs about 1.25x the normal input price, and a cache read about 0.1x. For a 50,000-token stable prefix reused 20 times (prices in units of the normal input rate):

| | No caching | With caching |
|---|---|---|
| First request | 50,000 | 62,500 (write at 1.25x) |
| Next 19 requests | 950,000 | 95,000 (reads at 0.1x) |
| Total prefix cost | 1,000,000 | 157,500 |

That is roughly an 84% cut on the repeated part, and the write pays for itself on the first reuse. Ratios vary by provider and model — check your provider's write price, read price, cache lifetime (TTL), and minimum prefix size before designing around them.

## Checklist

1. Sort prompt sections by how often they change; stable first.
2. Move every volatile field to the end.
3. Keep tool definitions byte-identical across calls.
4. Measure the cache hit rate from usage fields — do not assume it.
5. If the hit rate is low, diff two consecutive requests and find the first token that differs. That is your breaker.

Caching does not reuse answers and does not change what the model writes. It only stops you paying full price to re-read your own instructions.
