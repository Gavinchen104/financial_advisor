# ADR-0033: Retrieval evaluation suite with graded, pooled relevance labels

- Status: Proposed (2026-12-07)
- Work package: P2-L1 · Related: ADR-0029, ADR-0034 … 0038

## Context
Phase 1 measures retrieval only as recall@8 against gold evidence. Phase 2 has to compare
retrievers (Postgres FTS, our BM25, Gemini, base bge, fine-tuned bge, fusion, reranker) on standard
ranking metrics, with uncertainty, and without tuning on test. Gold labels exist for FinanceBench
(evidence pages) and the custom set (gold sources), but not for most passages a retriever returns.

## Options
| Option | Pros | Cons |
|---|---|---|
| Labels A. Gold evidence only (binary) | Free; already exists | Every other relevant passage counts as a miss, which penalizes retrievers that find *different* relevant text (common, since 10-K and 10-Q repeat facts) |
| Labels B. **Pooled graded labels**: pool the top-20 from every retriever per query; Claude Haiku grades each pair 0/1/2 via Batch with structured output; Gavin labels ~100 pairs → agreement + Cohen's κ ≥ 0.7 (the same protocol as the answer judge) | Fair across retrievers; graded relevance enables nDCG; cheap (< $1) | LLM labels are noisy; pool bias against retrievers added later (mitigated by re-pooling and by reporting the share of unjudged results in each top-10) |
| Labels C. Human-only labels | Gold standard | Days of labelling |
| Metrics A. **nDCG@10 (graded), MRR@10, recall@{8, 20, 50}, latency p50/p95; bootstrap 95% CIs over queries; paired randomization test on per-query nDCG between retrievers** | Standard IR metrics; paired tests fit the same-queries design (McNemar doesn't apply to continuous metrics) | More stats code |

**Query sets:**
- FinanceBench 10-K subset (page-level gold, local corpus; out-of-distribution: older PDFs)
- the custom set (passage-level gold)
- a held-out synthetic set (~300 questions generated the same way as the training data, but only
  from held-out tickers; ADR-0036)

All splits are by ticker, with the same dev/test discipline as ADR-0029.

## Decision
Labels B + Metrics A. Cheap sweeps run here too: the HNSW `ef_search` curve, BM25 `k1`/`b`, and
chunk size 300/450/700. Chunk-size sweeps re-embed only with the local model (free); Gemini
re-embeds cost ≈ $1.6 each, so they're not part of the sweep.

## Consequences
- Good: every retrieval claim in Phase 2 has a metric, an n and a CI.
- Accepted: label noise, measured by κ and reported.
- Revisit when: κ < 0.7 (refine the rubric on dev, or label more by hand).
