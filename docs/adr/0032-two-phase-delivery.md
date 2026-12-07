# ADR-0032: Deliver in two phases, baseline first, then learned retrieval

- Status: Accepted (decided by Gavin 2026-12-07)
- Related: ADR-0029, ADR-0031

## Context
ADR-0031 adds ~8–9 working days to a plan aimed at demo-ready by 2027-01-03. A fine-tuned
retriever can only be shown to *help* if there's a baseline and a labelled eval set to compare it
with, and both come out of the Phase 1 work (P2-F … P2-I).

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Two phases**: Phase 1 = plan v2 as written (working Ask + eval baseline, target Jan 3); Phase 2 = owned retrieval models, each measured against the Phase 1 baseline (~2 weeks, target Jan 17) | Something complete and interview-ready at Jan 3; the baseline every Phase 2 claim needs exists first; a Phase 2 slip doesn't break the demo | Two README/resume updates; some Phase 1 code (Postgres FTS ranking) may be replaced |
| B. One push to ~mid-January | One launch | Nothing demo-ready for ~6 weeks; no baseline until the end, so learned components are tuned blind |
| C. Hold Jan 3 and cut elsewhere (drop FinanceBench and stretch items) | Same date | Less public-benchmark evidence; a rushed ML phase over the holidays |

## Decision
A. Phase 2 starts when Phase 1's exit criteria are met. Its packages are P2-L1 … L5 in the plan.
Phase 1 gets two small changes so Phase 2 plugs in without rework:
- retrievers sit behind one interface, and fusion takes N ranked lists (P2-F)
- the eval stores every config's top-50 candidates per question, which become the pool for
  relevance labelling (P2-I)

## Consequences
- Good: an interview-ready system at Jan 3 whatever happens to Phase 2.
- Accepted: the resume line only gains ML claims ("fine-tuned retriever", "learning-to-rank")
  after Phase 2 results are committed.
- Revisit when: Phase 1 slips past Jan 8. Then Phase 2 moves by the same amount instead of
  overlapping it.
