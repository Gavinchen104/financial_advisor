# Architecture Decision Records — Stockify RAG / Ask

Each significant technical decision gets one short record here: the context, the options that were
really on the table, the pros and cons of each, what we chose, and what we accept as a consequence.
The plan (`docs/PROJECT2-PLAN.md`) says *what* to build and in what order. These records say *why*.

## When to write an ADR (and when not to)

Write an ADR when a decision is **hard to reverse, costs money, changes a contract (schema, API,
response shape), or would come up in an interview** ("why pgvector and not Pinecone?").
Small, local, easily reversed choices (a constant, a regex, a fixture layout) go in one line in
`docs/PROGRESS.md` → *Decisions*. When in doubt, write the ADR: it takes 15 minutes and later work
can point to it instead of repeating the argument.

Rules:
- One decision per file, numbered, never renumbered. Superseding a decision = new ADR + set the old
  one's status to `Superseded by ADR-00NN`. Don't rewrite history.
- Every ADR lists at least two real options with pros and cons. "Do nothing" counts when it's real.
- Put numbers in the record when we have them (dry-run counts, eval deltas, latency, $). An ADR whose
  bet is measured later says *how* it will be measured and the result gets appended under
  `## Outcome` when it's known.
- Status values: `Proposed` (planned, not built) → `Accepted` (built / signed off) → `Superseded` /
  `Deprecated`. Records for decisions made before this log existed are marked *retroactive*.
- ADRs that change the DB schema, the `/ask` response shape, or add a dependency need Gavin's
  sign-off (CLAUDE.md "ask before"). They stay `Proposed` until then.

## Template

```markdown
# ADR-00NN: <decision as a short imperative phrase>

- Status: Proposed | Accepted | Superseded by ADR-00MM
- Date: YYYY-MM-DD · Work package: P2-X · Related: ADR-…

## Context
What forces are at play: requirements, constraints, numbers.

## Options
| Option | Pros | Cons |
|---|---|---|

## Decision
What we do, stated so someone could check the code against it.

## Consequences
- Good: …
- Accepted costs / risks: …
- Revisit when: <the observable trigger that would reopen this>

## Outcome (append once measured)
```

## Index

| # | Decision | Status | Package |
|---|---|---|---|
| [0001](0001-record-decisions-as-adrs.md) | Record architecture decisions as ADRs | Accepted | — |
| [0002](0002-fixed-pipeline-not-agent-loop.md) | Fixed retrieval pipeline, not an agentic tool loop | Accepted (retroactive) | P2-F–H |
| [0003](0003-pgvector-single-store.md) | Postgres + pgvector as the single store for vectors, KG and app data | Accepted (retroactive) | P2-A |
| [0004](0004-kg-as-relational-tables.md) | Knowledge graph as relational tables, not a graph database | Accepted (retroactive) | P2-B |
| [0005](0005-embedding-model.md) | gemini-embedding-001 at 768 dims, L2-normalized | Accepted (retroactive); amended by 0035/0037 | P2-C |
| [0006](0006-halfvec-hnsw-exact-for-scoped.md) | halfvec + HNSW, with exact search for ticker-scoped queries | Accepted, amended 2026-12-07 | P2-A / P2-F |
| [0007](0007-section-bounded-chunking.md) | Section-bounded ~450-token chunks, 15% overlap, context header | Accepted (retroactive) | P2-C |
| [0008](0008-own-ixbrl-parser.md) | Own iXBRL → text parser with a measured section splitter | Accepted (retroactive) | P2-C |
| [0009](0009-two-llm-vendors.md) | Gemini for briefs + embeddings, Claude for Ask | Accepted (retroactive) | P2-A |
| [0010](0010-spend-controls.md) | Layered spend controls: dry-run, budget, daily cap, workspaces | Accepted (retroactive) | P2-A |
| [0011](0011-dual-dialect-tests.md) | SQLite unit lane + Postgres `pg` lane | Accepted (retroactive) | P2-A |
| [0012](0012-edge-provenance.md) | Provenance + evidence on every KG edge; DB graph with JSON fallback | Accepted (retroactive) | P2-B |
| [0013](0013-ingestion-universe.md) | Top-50 universe × (1 10-K + 2 10-Qs), hand-maintained list | Accepted (retroactive) | P2-C |
| [0014](0014-filing-retention-window.md) | Rolling retention window for filing text | Proposed | P2-C′ |
| [0015](0015-hybrid-retrieval-rrf.md) | Hybrid vector + full-text retrieval fused with RRF; no reranker yet | Proposed; amended by 0034/0038 | P2-F |
| [0016](0016-graph-retrieval-templates.md) | Intent-routed graph traversal templates, not GraphRAG or text-to-SQL | Proposed | P2-G |
| [0017](0017-relation-extraction.md) | LLM relation extraction with verbatim-quote verification | Proposed | P2-D |
| [0018](0018-structured-fact-sources.md) | XBRL companyfacts for fundamentals, yfinance snapshots for market data | Proposed | P2-D / P2-E |
| [0019](0019-citations-search-result-blocks.md) | Citations through `search_result` blocks | Proposed | P2-H |
| [0020](0020-grounding-as-code.md) | Grounding as code: number-level check, regenerate once, else abstain | Proposed | P2-H |
| [0021](0021-answer-model-routing.md) | Haiku 5.5 anonymous / Sonnet 5.5 signed-in; effort, refusals, fallbacks | Proposed | P2-H |
| [0022](0022-serving-buffered-verify.md) | Serve `/ask` in the existing app, buffered verify-then-send | Proposed | P2-H |
| [0023](0023-advice-policy-guard.md) | Deterministic advice-language guard + disclaimer on every answer | Proposed | P2-H |
| [0024](0024-untrusted-content-posture.md) | Treat questions, filings and model output as untrusted | Proposed | P2-H / P2-K |
| [0025](0025-caching.md) | Answer cache + prompt caching on the evidence prefix | Proposed | P2-H |
| [0026](0026-observability.md) | Observability from `ask_log` + structured logs; OpenTelemetry deferred | Proposed | P2-K |
| [0027](0027-production-db-neon.md) | One production database on Neon (free tier) | Proposed | P2-K |
| [0028](0028-trunk-delivery-feature-flag.md) | Merge to `main` behind `ASK_ENABLED` instead of a long-lived branch | Proposed | P2-K |
| [0029](0029-evaluation-design.md) | Evaluation: FinanceBench subset + custom set, ablation, calibrated judge | Proposed | P2-I |
| [0030](0030-ci-quality-gates.md) | CI quality gates: ruff, coverage floor, eval smoke on label | Proposed | P2-K |
| **Phase 2: own the retrieval models** | | | |
| [0031](0031-own-the-retrieval-rent-the-generator.md) | Own the retrieval half, rent only the answer-writing LLM | Accepted | Phase 2 |
| [0032](0032-two-phase-delivery.md) | Two phases: baseline first, then learned retrieval | Accepted | — |
| [0033](0033-retrieval-evaluation-suite.md) | Retrieval eval suite: pooled graded labels, nDCG/MRR/recall, paired tests | Proposed | P2-L1 |
| [0034](0034-own-bm25-sparsevec.md) | Our own BM25 stored as `sparsevec` in Postgres | Proposed (schema sign-off) | P2-L2 |
| [0035](0035-fine-tuned-dense-retriever.md) | Fine-tune bge-small with our own contrastive loop | Proposed | P2-L4 |
| [0036](0036-synthetic-training-data.md) | Synthetic training pairs with leakage and false-negative controls | Proposed | P2-L3 |
| [0037](0037-encoder-serving-gate.md) | Serve the fine-tuned encoder only if it wins, via our own numpy inference | Proposed | P2-L4 |
| [0038](0038-learned-reranker.md) | Feature-based reranker trained in torch, served in numpy | Proposed | P2-L5 |
| [0039](0039-ml-dependency-isolation.md) | ML deps in an `ml` group; production image without dev deps | Accepted | P2-K, Phase 2 |
