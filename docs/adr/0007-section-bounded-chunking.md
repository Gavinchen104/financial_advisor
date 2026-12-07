# ADR-0007: Section-bounded ~450-token chunks, 15% overlap, context header

- Status: Accepted (2026-10-31; retroactive record 2026-12-07)
- Work package: P2-C · Related: ADR-0005, ADR-0008, ADR-0019

## Context
10-K/10-Q text mixes long prose (MD&A, Risk Factors) and tables (financial statements). Citations
must point at a specific section of a specific filing. The embedding model takes ≤ 2,048 tokens.
`search_result` citations are whole-block, so smaller units cite more precisely.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Fixed-size windows over the whole document | Trivial | Chunks straddle Items (Risk Factors text ends up "in" MD&A); tables split mid-row; citations point at the wrong section |
| B. Section-bounded, ~450 tokens, 15% overlap, table rows atomic, header `"{company} {form} {period} — {section}"` | Citations map to a real Item; the header puts company/period words into both the embedding and the tsvector (helps scoped and keyword queries); rows never split, so numbers keep their labels | ~25.8k chunks (more rows, more storage); 15% overlap duplicates some text; size is a heuristic (chars/4) |
| C. Semantic chunking (embedding-similarity boundaries) | Topic-coherent chunks | Costs an embedding pass to chunk; non-deterministic boundaries; hard to test |
| D. Larger chunks (~1,000+ tokens) | Fewer rows, more context per hit | Coarser citations; more irrelevant text in the prompt; worse precision for numeric lookups |
| E. Parent–child (small chunks retrieved, larger parent sent) | Precise retrieval + context | More schema and logic; defer until the eval shows missing context is a failure mode |

## Decision
B. Sentence/row units inside a chunk become separate `search_result` content blocks at answer
time (ADR-0019), so citation granularity is finer than the retrieval unit.

## Consequences
- Good: section split succeeded for 144/148 filings (97%); fallbacks are counted in
  `results/ingest_summary.md`.
- Accepted: chunk size isn't tuned yet.
- Revisit when: P2-I error analysis shows truncated context ("answer needed the next paragraph") on
  > 10% of misses → try E, or a 300 vs 450 vs 700 sweep on the dev split (re-embed ≈ $1.6 each).
