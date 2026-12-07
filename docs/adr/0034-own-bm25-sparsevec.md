# ADR-0034: Our own BM25, stored as sparse vectors in Postgres

- Status: Proposed (2026-12-07; schema change needs sign-off)
- Work package: P2-L2 · Related: ADR-0015 (keyword side amended), ADR-0031, ADR-0033

## Context
Phase 1's keyword side is Postgres `ts_rank_cd`, which isn't BM25: it has no IDF saturation and no
length normalization tuned to the corpus. Postgres's english config also stems and splits financial
tokens badly ("10-K", "non-GAAP", "Item 1A", tickers). Owning keyword ranking is part of ADR-0031.
Constraint: Render has 512 MB of RAM, so a big in-process index is risky.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Keep `ts_rank_cd` | No work | Not BM25; weak tokenization for finance; not "built" |
| B. **Own BM25 as `sparsevec`**: our tokenizer (NFKC, lowercase, keeps hyphenated and alphanumeric tokens such as `10-k`, `non-gaap`, tickers and numbers; small stopword list; light suffix stripping, measured on vs. off); per-chunk weights `w(t,d) = tf·(k1+1) / (tf + k1·(1 − b + b·|d|/avgdl))` stored in a `sparsevec` column; IDF `ln(1 + (N − df + 0.5)/(df + 0.5))` applied on the query side; score = inner product (`<#>`) in SQL | True BM25 with `k1`/`b` tuned on dev; lives in Postgres (no app memory); exact scoring over the materialized ticker scope like ADR-0006; uses pgvector's existing `sparsevec` type (no new dependency) | Schema change (column + `bm25_terms` vocab/df table + corpus stats); `avgdl` and IDF drift as filings arrive, so stats and weights are recomputed on each weekly refresh (~26k rows, seconds) |
| C. In-memory inverted index in the app (numpy CSR) | Fast; no schema change | ~50+ MB of RAM in a 512 MB instance; rebuild on every boot and refresh; two copies of truth |
| D. ParadeDB `pg_search` (real BM25 engine in Postgres) | Production-grade BM25 | Availability on Neon's free tier not guaranteed; not "built"; another extension to depend on |
| E. `rank_bm25` library | Ten lines of code | New dependency; pure-Python in-memory scoring; not "built" |

## Decision
B. Separate vocab and stats per `corpus` (`live`, `financebench`). Unscoped queries use an exact scan
over all ~26k chunks if the benchmark shows p95 < 150 ms, else an HNSW `sparsevec_ip_ops` index
(chunks have far fewer than its 1,000 non-zero limit). Hybrid fusion then uses our BM25 in place of
`ts_rank_cd` if dev nDCG@10 improves (ablation row R5).

## Consequences
- Good: keyword ranking we can explain line by line and tune; a measurable R4 → R5 step.
- Accepted: a migration (sign-off) and a stats-refresh step in the weekly job.
- Revisit when: our BM25 doesn't beat `ts_rank_cd` on dev. Then keep the code and the result,
  and keep `ts_rank_cd` in production.
