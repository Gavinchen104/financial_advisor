# ADR-0006: halfvec + HNSW, with exact search for ticker-scoped queries

- Status: Accepted 2026-10-28 (halfvec + HNSW, retroactive); amendment (scoped exact search) Proposed 2026-12-07
- Work package: P2-A, P2-F · Related: ADR-0003, ADR-0015

## Context
`filing_chunks.embedding` is `halfvec(768)` with an HNSW cosine index (migration `7b3e9d2c4a1f`).
Most `/ask` questions are **scoped to 1–4 tickers**. With 50 tickers, one ticker is ~2% of rows.
pgvector applies `WHERE` filters **after** the approximate index scan, so
`WHERE ticker = ANY(:t) ORDER BY embedding <=> :q LIMIT 50` with `ef_search = 40` returns on average
~1 row for a single ticker. That is a silent recall bug in the plan's original P2-F SQL.

## Options
| Option | Pros | Cons |
|---|---|---|
| Storage: `vector` (fp32) vs `halfvec` (fp16) | fp32: no precision loss | fp32: 2× size (3 KB vs 1.5 KB per vector); halfvec recall loss is negligible for normalized 768-d vectors |
| Index: HNSW vs IVFFlat vs none | HNSW: best recall/latency, no training step, incremental inserts | HNSW: slower builds, more memory; IVFFlat needs `lists` tuning and re-training as data grows; none = exact scan of 26k rows (~20–40 ms, fine today, linear growth) |
| Filtered queries, a: raise `ef_search` | One setting | Recall still depends on selectivity; slows unfiltered queries |
| Filtered queries, b: pgvector ≥ 0.8 iterative scans (`hnsw.iterative_scan = relaxed_order`) | Keeps the index; scans until LIMIT is met | Needs 0.8 on prod (check Neon); results slightly out of order (we re-rank by distance anyway) |
| Filtered queries, c: **exact KNN over the filtered rows** (`WITH c AS MATERIALIZED (SELECT … WHERE corpus = :c AND ticker = ANY(:t))` then `ORDER BY embedding <=> :q`) | Recall = 1.0; ~1–3k rows per scope → a few ms; no version dependency; deterministic (good for eval) | Linear in scope size; needs a size guard |

## Decision
halfvec + HNSW stay. Retrieval uses **exact KNN when the ticker scope has ≤ 20k chunks** (every
realistic scope today) and **HNSW with iterative scans** (falling back to `ef_search = 100`) for
unscoped/sector queries. `retrieve.py` picks the path; `bench_retrieval.py` records both.

## Consequences
- Good: no silent under-retrieval; the ablation measures retrieval quality, not ANN artifacts.
- Accepted: two query paths to test. A `@pg` test asserts a single-ticker query returns `k` rows.
- Revisit when: a single scope exceeds 20k chunks, or exact-path p95 > 100 ms.
