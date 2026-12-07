# ADR-0014: Rolling retention window for filing text

- Status: Proposed (2026-12-07)
- Work package: P2-C′ (finish ingestion) · Related: ADR-0013, ADR-0018, ADR-0027

## Context
The plan says "never refetch an accession" but says nothing about **removing** superseded filings.
The weekly `refresh-filings` job adds ~50 10-Qs per quarter (~5k chunks, ~30 MB) with no upper bound,
so the free tier fills in about a year. The dry run is also five weeks old: Q3 10-Qs filed since
2026-11-01 aren't in it.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Keep everything | Text questions about old periods work | Unbounded storage; the "latest" retrieval scope gets noisier as old filings compete with new ones |
| B. **Rolling window for text** (latest 1 10-K + 2 10-Qs per ticker): when a newer filing lands, delete the superseded `filing_docs` row (chunks cascade); keep its `filing:` KG node (`props.pruned_at`), its filing-sourced edges (quotes stored on the edge) and its XBRL facts | Bounded storage (~150–170 MB steady state); retrieval always hits current text; history for numbers stays in `kg_facts` (multi-year XBRL) | Questions quoting older filing *text* get `INSUFFICIENT_EVIDENCE`; cached raw HTML stays on disk (by design, so re-ingest is free) |
| C. Time-partitioned table + archive tier | Keeps history cheaply | Partitioning overhead for 26k rows; no cold tier on the free plan |

## Decision
B, as a `--prune` step in `scripts/ingest_filings.py` (default on in the weekly job), with
`--dry-run` listing what would be pruned. No schema change: pruned status lives in the filing
node's `props`. The FinanceBench corpus (`corpus='financebench'`) is local-only and never pruned.

## Consequences
- Good: storage is flat over time; the README can state the window honestly.
- Accepted: older text isn't answerable. Valuation and trend answers rely on XBRL facts, which keep
  history.
- Revisit when: users ask about older filings often (`ask_log` abstentions with an explicit
  older period), so the window should be 2 10-Ks.
