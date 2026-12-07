# ADR-0013: Top-50 universe × (1 10-K + 2 10-Qs), hand-maintained list

- Status: Accepted (2026-10-31; retroactive record 2026-12-07)
- Work package: P2-C · Related: ADR-0014, ADR-0027

## Context
Storage (~0.5 GB free tier), embedding cost and SEC fair-access limits rule out indexing all ~500
S&P names with history. The audience ("Alex", 3–8 positions) mostly holds mega-caps.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Top 50 by market cap, latest 1 10-K + 2 10-Qs, list in `data/universe.txt`; other tickers on demand | ~148 filings / ~26k chunks / ~$1.61 / ~150–170 MB; covers most of what new investors hold; on-demand ingestion handles the long tail | Hand-maintained list drifts; tickers outside it pay a ~20 s first-ask ingestion |
| B. Full S&P 500, same depth | Complete coverage | ~10× storage (> 1.5 GB), doesn't fit the free tier; ~$16 embeddings; weekly refresh much heavier |
| C. Top 50 with 3 years of history | Trend questions from text | ~3× storage; most trend questions are better served by XBRL facts (ADR-0018) |

## Decision
A. The list moves to KG market-cap facts once P2-E snapshots exist (then it's derived, not typed).

## Consequences
- Good: fits the free tier with room to spare.
- Accepted: on-demand ingestion latency for the long tail (P2-H), and the list needs a refresh rule.
- Revisit when: storage stays < 50% of quota after a quarter of refreshes → consider top 100.
