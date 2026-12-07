# ADR-0002: Fixed retrieval pipeline, not an agentic tool loop

- Status: Accepted (2026-10-28; retroactive record 2026-12-07)
- Work package: P2-F, P2-G, P2-H · Related: ADR-0016, ADR-0020, ADR-0021

## Context
`/ask` must answer questions about equities, valuations and sector relationships from filings, KG
facts and market data, cite everything, and stay cheap enough for a public demo (daily cap $1).
Two shapes are common in 2026: a code-controlled pipeline (resolve → retrieve → answer) or an agent
that decides which search tools to call and when to stop.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Fixed pipeline: resolve entities + intent → hybrid + graph retrieval → one cited answer call (only tool: `calculate`) | Predictable cost and latency (1 intent call + 1 answer call, ≤ 3 tool turns); every stage is unit-testable and can be ablated (R1–R4); retrieval quality is measurable separately from generation; easy to explain | Can't recover when the first retrieval misses (no "search again"); intent taxonomy must be maintained by hand; multi-step questions outside the templates get weaker answers |
| B. Agentic loop: Claude gets `search_filings`, `get_facts`, `graph_paths` tools and iterates | Handles open-ended and multi-hop questions; self-corrects bad retrieval | 2–10× cost and latency per question, high variance; hard to evaluate stage by stage; harder to guarantee the grounding contract; budget enforcement per request gets complicated |
| C. Hosted agent (Managed Agents) | No loop to host | Same cost/variance issues as B plus session runtime billing; overkill for a single-question Q&A endpoint |

## Decision
A. The only model-callable tool is `calculate` (pure arithmetic, no side effects). Retrieval breadth
comes from deterministic expansion (ADR-0016), not from the model deciding to search again.

## Consequences
- Good: the ablation can attribute gains to hybrid search and KG traversal; cost per question is
  bounded and predictable (≈ $0.003–0.005 Haiku, ≈ $0.04–0.06 Sonnet).
- Accepted: weaker answers for question shapes outside the intent templates; they should end in
  `INSUFFICIENT_EVIDENCE` rather than a guess (measured as over-abstention in P2-I).
- Revisit when: the eval's error analysis shows > 20% of wrong/abstained answerable items were
  "right evidence existed but first-pass retrieval missed it". Then try one bounded
  "retrieve again with a reformulated query" step before a full agent loop.
