# ADR-0003: Postgres + pgvector as the single store for vectors, KG and app data

- Status: Accepted (2026-10-28; retroactive record 2026-12-07)
- Work package: P2-A · Related: ADR-0004, ADR-0006, ADR-0027

## Context
We need vector search over ~26k chunks (dry run: 25,783 for 148 filings), full-text search over the
same chunks, a knowledge graph, and the existing app tables (users, watchlists, holdings, caches).
Retrieval joins chunks with filing metadata and KG facts. Hosting must fit a free tier.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Postgres + pgvector (vectors, FTS, KG, app data in one DB) | One system to run, back up and migrate (Alembic); hybrid search in one SQL query; joins and transactions across chunks/KG/metadata; free tiers available (Neon, Supabase); widely known in industry | Vector performance below dedicated engines at 10M+ scale; HNSW + filters needs care (ADR-0006); FTS weaker than Elasticsearch/BM25 engines |
| B. Dedicated vector DB (Pinecone, Qdrant, Weaviate) + Postgres | Managed ANN at large scale; built-in filtering | Two stores to keep in sync (accession deletes, re-embeds); no join with KG; hybrid needs app-side fusion; another vendor/key/free-tier limit |
| C. Elasticsearch/OpenSearch (BM25 + kNN) | Best-in-class keyword search; hybrid built in | Heavy to host (JVM, RAM well beyond a free tier); still need Postgres for app + KG |
| D. In-process FAISS / numpy over a file | Fast, free, no infra | No persistence/concurrency story for a web app; reload on every deploy; no FTS |

## Decision
A, requiring pgvector ≥ 0.7 (halfvec); ≥ 0.8 recommended for iterative index scans (ADR-0006).

## Consequences
- Good: hybrid retrieval is one round trip; `ON DELETE CASCADE` keeps chunks, docs and filing nodes
  consistent; the same Alembic history covers everything.
- Accepted: we own index tuning (`hnsw.ef_search`, filters); at ~26k rows that's cheap.
- Revisit when: corpus > ~2M chunks or p95 retrieval > 300 ms after tuning (measured by
  `scripts/bench_retrieval.py`, P2-F).
