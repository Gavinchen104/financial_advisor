# ADR-0015: Hybrid vector + full-text retrieval fused with RRF; no reranker yet

- Status: Proposed (2026-12-07). **Amended the same day:** the keyword side may move from `ts_rank_cd` to our own BM25 (ADR-0034), and the deferred reranker is now planned as a learned reranker (ADR-0038). Both are Phase 2 changes, measured as ablation rows R5 and R7. RRF stays the Phase 1 fusion and the reranker's baseline.
- Work package: P2-F · Related: ADR-0006, ADR-0029

## Context
Filing questions mix paraphrase ("how exposed are they to China?") with exact tokens (line items,
"Item 1A", segment names, tickers). Dense vectors miss exact-token matches; keyword search misses
paraphrase. Both signals must be combined in one cheap query.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Vector only | Simplest; good on paraphrase | Misses exact line items and rare tokens (R1 in the ablation) |
| B. **Vector (top 50) + Postgres FTS `websearch_to_tsquery` (top 50), Reciprocal Rank Fusion with k = 60** | Rank-based, so no score calibration between cosine and `ts_rank_cd`; one SQL statement; well-studied (Cormack et al. 2009); a standard industry baseline | `ts_rank_cd` isn't BM25; the english stemmer mangles some financial tokens; k = 60 is a convention, not tuned |
| C. Weighted score fusion (α·cos + (1−α)·bm25) | Tunable | Needs score normalization per query; α overfits a small dev set |
| D. True BM25 (ParadeDB `pg_search`, Elasticsearch) | Better keyword ranking | Extension availability on Neon free isn't guaranteed; ES too heavy (ADR-0003) |
| E. Add a reranker (Cohere/Voyage rerank API, local cross-encoder, or Haiku as listwise reranker) | Usually +5–15% precision@k on top of hybrid | New vendor or ~400 MB model in a 512 MB instance, or +1 LLM call per question (latency, cost); not on the resume, so it isn't needed to back a claim |

## Decision
B as the default (`mode ∈ {vector, fts, hybrid}` exposed for the ablation), k = 8 results,
optional filters (form, section, period). E is **deferred**, not rejected: try it only if P2-I
shows retrieval misses are the dominant failure.

## Consequences
- Good: the R1 → R2 ablation row measures exactly what keyword search adds.
- Accepted: FTS ranking quality is "good enough", not best. A `simple`-config tsvector for
  identifiers is a cheap follow-up if error analysis shows stemmer misses.
- Revisit when: recall@8 on dev < 0.8 with gold evidence present in the corpus.
