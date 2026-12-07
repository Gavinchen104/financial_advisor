# ADR-0022: Serve `/ask` in the existing app, buffered verify-then-send

- Status: Proposed (2026-12-07)
- Work package: P2-H · Related: ADR-0020, ADR-0026, ADR-0028

## Context
An answer takes ~1 intent call + query embedding + SQL + 1 answer call (+ ≤ 3 `calculate` turns,
+ 1 possible regeneration): roughly 3–8 s on Haiku, 8–20 s on Sonnet with thinking. The grounding
guarantee (ADR-0020) needs the **complete** answer before anything is shown. The app is a single
FastAPI process on a 512 MB Render instance serving a few hundred users.

## Options
| Option | Pros | Cons |
|---|---|---|
| Delivery A. Token streaming (SSE) of the draft answer | Best perceived latency | Unverified numbers reach the user before the check runs, which breaks the core guarantee; retracting streamed text is bad UX |
| Delivery B. **Buffered JSON: verify, then send**; the UI shows an honest working state ("Checking every number against the filings…") with elapsed time | Guarantee holds; simple to test; cacheable | Waits of 5–20 s; no partial output |
| Delivery C. Buffered + SSE *stage* events (retrieving → drafting → verifying), never draft text | Honest progress without leaking unverified text | More frontend and server code; a stretch goal |
| Placement A. **Router inside the existing app** (`src/rag/router.py`) | Reuses auth, rate limiting, DB session and deploy; one service to run | LLM waits occupy threadpool workers (default 40); a slow vendor can starve brief requests |
| Placement B. Separate Ask service | Independent scaling and failure isolation | Second deploy, second free-tier instance with its own cold starts, cross-service auth; not justified at this traffic |

## Decision
Buffered verify-then-send (B) inside the existing app (Placement A), as a sync `def` endpoint
(the Anthropic and Gemini clients are sync; FastAPI runs it in the threadpool). Per-call timeouts:
Claude 45 s, embeddings 10 s; overall request budget 60 s, then abstain with "took too long".
Stage SSE (C) is a stretch goal after P2-I.

## Consequences
- Good: the guarantee holds by construction; one deploy.
- Accepted: perceived latency. p50/p95 per model are reported in the scorecard and README, not
  hidden.
- Revisit when: concurrent `/ask` load starves `/brief` (threadpool saturation in logs), which would
  mean an async client or a separate worker; or users abandon before answers arrive (`ask_log`
  client-abort rate).
