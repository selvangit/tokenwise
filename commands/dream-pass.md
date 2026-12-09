---
description: End-of-day memory cleanup — compress MEMORY.md under the 200-line loading limit
---

Run a dream pass on this project's memory. Claude Code only loads the first 200 lines (about 25 KB) of MEMORY.md — anything below that line is never read, so memory past the wall is pure cost.

**Read:** MEMORY.md, every `.md` file under 100 lines in this project, and my last 5 sessions.

**Fix:**
- Delete duplicates and anything contradicted by a later decision.
- Compress old step-by-step history into its outcome and the reason behind it.
- Keep: decisions and their reasons, open questions, next steps, and facts that are expensive to rediscover.
- Move anything that would push the file past 200 lines into a separate note file, and leave a single pointer line to it in MEMORY.md.
- Add nothing you cannot point to in what you read.

**Show me the complete new MEMORY.md before you write it**, with a short list of what you deleted, compressed, and moved. Write it only after I say yes.
