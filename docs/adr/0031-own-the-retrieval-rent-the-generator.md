# ADR-0031: Own the retrieval half, rent only the answer-writing LLM

- Status: Accepted (decided by Gavin 2026-12-07)
- Work package: Phase 2 (P2-L1 … L5) · Related: ADR-0005, ADR-0015, ADR-0032 … 0039

## Context
Interview concern: in plan v2 every *learned* component is rented. Gemini makes the embeddings and
Claude writes answers, classifies intent, extracts relations and grades. An ML-leaning interviewer
can fairly say "you called APIs". The pipeline itself is already hand-built (no LangChain,
LlamaIndex or hosted RAG service): parser, chunker, hybrid SQL, RRF, graph traversal, citation
mapping, grounding check. Gavin wants the project to show that we can **build RAG from scratch**.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Own the retrieval ("R"), rent the generator ("G")**: our own BM25, a fine-tuned open-source dense encoder, a trained reranker, and a full ranking-metric eval suite; Claude still writes answers | Answers the "rented ML" criticism exactly where RAG interviews dig (retrieval quality); builds on Gavin's PyTorch background; measurable against the Gemini/Postgres baseline; can remove Gemini from the Ask path if our model wins | +8–9 working days; training deps; more code to own; our small model may not beat Gemini |
| B. A + our own HNSW index instead of pgvector | Shows algorithms skill | +2–3 more days; at ~26k vectors exact search already takes milliseconds, so it speeds up nothing; pgvector stays in prod anyway |
| C. B + a self-hosted open-weights LLM instead of Claude | "Nothing rented" | Can't run on the free 512 MB / no-GPU server; weaker citations and grounding; 2+ weeks; interviewers rarely expect a self-hosted generator, and choosing it signals weak build-vs-buy judgment |
| D. Keep scope; just state clearly that the pipeline is framework-free | No new work | Leaves the "rented ML" criticism unanswered |

## Decision
A. Owned in Phase 2: keyword ranking (ADR-0034), dense retriever (ADR-0035/0036, served per the
gate in ADR-0037), learned reranker (ADR-0038), retrieval evaluation (ADR-0033). Still rented:
Claude for answers, intent, relation extraction and judging; Gemini for briefs (and for Ask
embeddings unless our model wins). pgvector stays as the vector index.

## Consequences
- Good: the interview story becomes "I built the retriever and proved it with ranking metrics",
  not "I called an embedding API".
- Accepted: a longer timeline (ADR-0032), training dependencies (ADR-0039), and the possibility
  that the result is "our model reaches X% of Gemini at zero per-query cost". That gets reported
  as is.
- Revisit when: Phase 2 results are in. If the learned components don't beat the baseline, the
  production path stays on the Phase 1 retrievers and the comparison stays in the README.
