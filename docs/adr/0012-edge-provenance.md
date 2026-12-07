# ADR-0012: Provenance + evidence on every KG edge; DB graph with JSON fallback

- Status: Accepted (2026-10-28; retroactive record 2026-12-07)
- Work package: P2-B · Related: ADR-0004, ADR-0017, ADR-0020

## Context
The resume promises "users can verify every claim". A KG edge used as evidence ("AAPL depends on
TSM") is only verifiable if we know where it came from. The curated JSON graph has no provenance;
filing-extracted edges will carry quotes.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. `source ∈ {curated, gics, filing}` + `evidence` + `accession` + `confidence` on every edge; curated and GICS edges for the same pair kept as separate rows; query API dedupes per counterparty | Each edge is citable on its own; rankers can prefer filing-backed edges; the ablation can measure provenance-aware ranking; curated vs. filing agreement becomes a metric | More rows; dedupe logic in the query API; schema follow-up (`props`, partial unique index `c4d1e8a2f906`) |
| B. Single merged edge per pair with a list of sources | Fewer rows | Upserts get complicated; per-source evidence and confidence are lost or nested |
| C. No provenance; cite the KG as a whole | Simple | A "the graph says so" citation can't be verified; contradicts the resume claim |

Backend selection: DB graph when Postgres is configured and seeded, else the checked-in JSON, so
SQLite tests and a brief-only deploy keep working.

## Decision
A, with the dual-backend `KnowledgeGraph` and parity tests (DB ↔ JSON on 11 tickers).

## Consequences
- Good: `/context` exposes `source`/`evidence`; graph evidence in `/ask` cites a filing quote or
  says "curated relationship (Stockify editorial)".
- Accepted: curated edges are cited as editorial, so they're weaker evidence than a filing quote.
  The answer prompt says so.
- Revisit when: filing-extracted edges cover most curated pairs (agreement rate in
  `results/kg_ingest.md`). Then curated edges could become a fallback only.
