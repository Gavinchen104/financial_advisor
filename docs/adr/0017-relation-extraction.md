# ADR-0017: LLM relation extraction with verbatim-quote verification

- Status: Proposed (2026-12-07)
- Work package: P2-D · Related: ADR-0012, ADR-0021

## Context
"Ingests SEC filings … into a knowledge graph" means filings must add edges, not just chunks.
10-K Items 1, 1A and 7 name customers, suppliers, competitors and partners in free text.
~50 10-Ks × 3 sections ≈ 150 requests.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Claude Haiku 5.5 via Batch, structured output (`Relations` schema), `effort: low`; keep a relation only if its `evidence_quote` is a normalized substring of the section; entity linking by exact name/alias → `rapidfuzz token_sort_ratio ≥ 92` → new `org:` node** | Good recall on varied phrasing; Batch is 50% off (< $1 total); quote verification rejects hallucinated relations deterministically; every edge carries a checkable quote | Batch latency (minutes to an hour); fuzzy linking can mis-merge similar names; precision needs a human sample |
| B. spaCy NER + dependency/regex patterns | Free, deterministic | Low recall on how filings phrase relationships ("we rely on a limited number of foundry partners, including TSMC"); a lot of hand-written patterns |
| C. Sonnet 5.5 instead of Haiku | Higher extraction quality | ~20× the price for a task where verification already filters errors; decide only if Haiku precision is poor |
| D. Skip extraction; rely on curated edges | No cost | The KG isn't "filing-fed", so the resume claim isn't backed |

## Decision
A. Haiku 5.5 has no server-side refusal fallback and Batch rejects `fallbacks`, so a `refusal`
result is logged and counted like an `errored` one. Precision is measured by labelling 30 random new
edges (Wilson 95% CI) in `results/kg_ingest.md`.

## Consequences
- Good: filing-backed edges with quotes; agreement with curated edges becomes a reported number.
- Accepted: some true relations are dropped when the model paraphrases instead of quoting
  (measured as the verification-failure rate).
- Revisit when: labelled precision < 0.8 (try Sonnet on the failing sections) or verification
  failures > 30% (loosen normalization, never matching).
