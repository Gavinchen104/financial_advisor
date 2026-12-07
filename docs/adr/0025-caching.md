# ADR-0025: Answer cache + prompt caching on the evidence prefix

- Status: Proposed (2026-12-07)
- Work package: P2-H · Related: ADR-0014, ADR-0020, ADR-0022

## Context
Popular questions repeat ("What does NVDA do?"). Within one request the same evidence prefix is
re-sent up to 5 times (calculate tool turns + one regeneration). Prompt caching is a prefix match
with a model-dependent minimum length: the system prompt + tool definition alone (~600 tokens) is
probably below it, but system + evidence (~4–8k tokens) is above it.

## Options
| Option | Pros | Cons |
|---|---|---|
| Answer cache A. None | Always fresh | Pays again for identical questions |
| Answer cache B. **DB cache keyed by (normalized question, sorted ticker set, model tier, latest accession set, market `as_of` date for valuation intents), TTL 24 h** (same pattern as `brief_cache`) | Repeat questions cost $0 and return in ms; key invalidates itself when a new filing lands or the market snapshot changes | Paraphrases miss; stores answers (fine: no user data in them) |
| Answer cache C. Semantic cache (embed the question, nearest cached answer above a threshold) | Hits on paraphrases | Wrong-answer risk when two questions are close but different ("revenue" vs "net income"); threshold tuning |
| Prompt cache A. None | Simple | Full input price on every tool turn and regeneration |
| Prompt cache B. **`cache_control` breakpoint on the last `search_result` block** (system → tools → evidence prefix; the question after it) | Tool turns and regenerations read the prefix at 0.1× (Haiku) / 0.05× (Sonnet) input price and with lower time-to-first-token; verify via `usage.cache_read_input_tokens` | Cache writes cost 1.25×, so single-turn requests pay a small premium; needs a stable byte-identical prefix (sorted evidence, no timestamps) |

## Decision
Answer cache B and prompt cache B. Cache hits are logged in `ask_log` (`cached`, cache-read
tokens). Cost math in `config.cost_usd` already handles cache read/write multipliers.

## Consequences
- Good: lower cost per completed answer on multi-turn requests; instant repeats.
- Accepted: a 24 h-stale answer is possible for non-valuation questions (the filing set changes at
  most weekly).
- Revisit when: the measured cache-write premium exceeds read savings over a week of traffic
  (then put the breakpoint only on requests with tool use or regeneration).
