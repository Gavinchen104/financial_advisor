# ADR-0016: Intent-routed graph traversal templates, not GraphRAG or text-to-SQL

- Status: Proposed (2026-12-07)
- Work package: P2-G · Related: ADR-0002, ADR-0004, ADR-0012

## Context
"Knowledge-graph traversal" is a resume claim. Relationship questions ("How exposed is AAPL to
TSMC?"), comparisons and valuation questions need structured facts and multi-hop paths that chunks
don't encode. The KG is small (thousands of edges) and has provenance per edge.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Intent routing + fixed templates**: single_company/valuation → facts + top edges; comparative/sector → 1-hop expansion (top 3 by weight) then hybrid retrieval over the expanded set; relationship → BFS ≤ 2 hops between resolved entities, each path rendered as evidence with per-edge provenance; filing-backed edges rank above curated | Deterministic, testable, cheap; the ablation (R2 → R3) measures it; every path is citable | Fixed set of question shapes; the intent classifier is a failure point |
| B. Microsoft-style GraphRAG (LLM-built entity graph + community summaries) | Good at global "sensemaking" questions over unstructured corpora | Expensive indexing (LLM over every chunk); summaries are model-written, so they're weaker evidence than filing quotes; we already have a typed KG |
| C. Text-to-SQL / text-to-Cypher by the LLM | Flexible | Injection and correctness risk; hard to evaluate; one more model call; query results still need provenance wiring |
| D. KG triples as text, embedded alongside chunks | Trivial to add | Loses multi-hop structure; triples compete with chunks in ranking |

## Decision
A. Intent via a cheap Haiku structured-output call (`effort: low`), with rules short-circuiting
obvious cases ($TICKER + "P/E" → valuation) to save calls. Evidence budget: ≤ 12 items
(≤ 8 chunks, ≤ 4 KG items), stable order.

## Consequences
- Good: the graph contributes measurable evidence, not just a visual.
- Accepted: an intent misclassification sends the question down the wrong template; intent accuracy
  is reported in the scorecard (gold intent labelled on the custom set).
- Revisit when: `unknown` intent > 15% of live traffic, or relationship accuracy lags other types by
  more than its CI width.
