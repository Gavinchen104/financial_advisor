# ADR-0004: Knowledge graph as relational tables, not a graph database

- Status: Accepted (2026-10-28; retroactive record 2026-12-07)
- Work package: P2-B · Related: ADR-0003, ADR-0012, ADR-0016

## Context
The KG has 524 nodes and 3,811 edges today (seeded 2026-10-28) and will gain filing nodes, `org:`
counterparties and XBRL/market facts: thousands of rows, not millions. Queries are 1-hop
neighbors, ≤ 2-hop paths and fact lookups by (node, metric, period).

## Options
| Option | Pros | Cons |
|---|---|---|
| A. `kg_nodes` / `kg_edges` / `kg_facts` tables in Postgres; traversal in Python (in-memory adjacency) + SQL | Same DB as chunks, so evidence and edges join; Alembic migrations; tiny graph fits in memory (BFS in microseconds); no new infra | No Cypher; deep or weighted path queries need code; graph algorithms are hand-written |
| B. Neo4j (AuraDB free) | Cypher, path queries and graph algorithms built in; strong "KG" signal on a resume | Second database and sync job; no join with pgvector chunks; free tier limits and pauses; another credential in prod |
| C. Apache AGE (Cypher inside Postgres) | Cypher without a second DB | Extension not offered on Neon/Supabase free tiers; young ecosystem |
| D. Keep `sp500_graph.json` only | Zero work | No provenance, no filing-derived edges, no facts, not queryable with chunks |

## Decision
A. `KnowledgeGraph` keeps one query API over both backends (DB when seeded, JSON fallback;
ADR-0012). Paths are BFS over an in-memory adjacency built from `kg_edges`, which is fine below
~10⁵ edges.

## Consequences
- Good: evidence from edges (`evidence`, `accession`) and chunks lives in one transaction scope;
  one backup; one migration tool.
- Accepted: "graph database" is not on the stack list. The interview answer is that at this size a
  graph DB adds an operational dependency without a capability we need.
- Revisit when: edges > 10⁵, or we need weighted shortest paths / centrality across the full graph
  at request time.
