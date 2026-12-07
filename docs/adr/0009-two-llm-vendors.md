# ADR-0009: Gemini for briefs + embeddings, Claude for Ask

- Status: Accepted (2026-10-28; retroactive record 2026-12-07)
- Work package: P2-A · Related: ADR-0005, ADR-0019, ADR-0021

## Context
The brief pipeline uses Gemini 2.5 Flash with Google Search and must stay untouched. Ask needs
passage-level citations, structured outputs (extraction, intent, judging), a Batch API, and Max-plan
API credits are available for Claude. Anthropic has no embedding model.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Keep Gemini for briefs + embeddings, Claude for answers/extraction/judging | Claude's `search_result` blocks return native citations with `cited_text`, which is the core of the grounding guarantee; Batch at 50% off for extraction and judging; Max credits cover the Claude spend; the brief pipeline is untouched | Two vendors: two keys, two outage surfaces, two price tables; a mixed stack to explain |
| B. Gemini for everything | One vendor, one key | No equivalent search-result citation API (we would parse model-written markers and verify them ourselves); rewrite of the cost/budget layer for a different SDK |
| C. Claude for everything, plus a third-party embedding vendor | One LLM vendor | Still two vendors (embeddings); would have to migrate the working brief pipeline, which is out of scope |

## Decision
A. All Claude calls go through `src/rag/llm.py`, all embedding calls through `src/rag/embed.py`
(CLAUDE.md rules), so each vendor sits behind one module.

## Consequences
- Good: each job uses the vendor feature it needs; vendor swaps are one module each.
- Accepted: a Gemini outage breaks query embedding → `/ask` returns 503 with a clear message
  (the KG-only path could still work; not built unless needed).
- Revisit when: one vendor offers both native citations and embeddings at equal quality, or
  operational incidents from the split show up in `ask_log`.
- Update 2026-12-07: if our fine-tuned encoder passes the serving gate (ADR-0037), the Ask path no
  longer calls Gemini at all. Gemini then stays only for the brief feature.
