# ADR-0005: gemini-embedding-001 at 768 dimensions, L2-normalized

- Status: Accepted (2026-10-28; retroactive record 2026-12-07). **Amended 2026-12-07 by ADR-0035 / ADR-0037:** Phase 2 fine-tunes `bge-small-en-v1.5` (option D, now fine-tuned rather than off the shelf). It replaces Gemini in the Ask path only if it passes the serving gate. Until then this decision stands.
- Work package: P2-C · Related: ADR-0006, ADR-0009

## Context
The universe dry run is ~10.7M embedding tokens (chars/4 estimate). Storage on a free Postgres tier
is ~0.5 GB. The app already holds a Gemini key for briefs. Financial text mixes prose, tables and
exact identifiers.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. `gemini-embedding-001`, 768-d (Matryoshka truncation), task types DOCUMENT/QUERY | Strong retrieval quality; existing vendor and key; ~$1.61 for the universe; 768-d halves storage vs 1536 and quarters it vs 3072; asymmetric task types help question → passage matching | Must L2-normalize below 3072-d ourselves; 2,048-token input cap; no usage counts returned (cost is an estimate); upgrading to `gemini-embedding-2` means re-embedding everything |
| B. Same model at 3072-d | Best quality from this model | 4× storage (~200+ MB of vectors alone); pgvector HNSW `vector` type caps at 2,000 dims (halfvec at 4,000) |
| C. OpenAI `text-embedding-3-small/large` or Voyage finance models | Good quality; Voyage has a finance-tuned model | New vendor + key + billing for a third provider; marginal gain unmeasured |
| D. Local sentence-transformers (e.g. bge-small) | Free, offline, deterministic | CPU embedding of 26k chunks is slow on a laptop; query embedding at request time needs the model in the 512 MB Render instance; lower quality on long financial passages |

## Decision
A. `filing_docs.embed_model` / `embed_dim` record the model per document; never mix models in one
index (CLAUDE.md rule).

## Consequences
- Good: lowest-friction choice that is still strong; storage fits the free tier.
- Accepted: vendor lock-in for the index. A model change is a full re-embed (≈ $1.6 + an hour),
  done as a new `corpus` value and swapped atomically.
- Revisit when: retrieval recall@8 on the dev split is the bottleneck in error analysis (P2-I),
  and a 20-question A/B against another model shows a gain above the CI width.
