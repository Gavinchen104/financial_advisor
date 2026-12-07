# ADR-0038: Learned reranker: feature-based, trained in torch, served in numpy

- Status: Proposed (2026-12-07; lightgbm not approved on 2026-12-07)
- Work package: P2-L5 · Related: ADR-0015 (reranker deferral superseded), ADR-0016, ADR-0033

## Context
RRF fuses ranks blindly. A learned reranker can weigh signals that RRF ignores: score margins,
section, form, recency, ticker match, KG support, number overlap with the question. It has to run in
well under 50 ms on the free CPU, and add no runtime dependency.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Feature-based learning-to-rank, trained in torch, served as numpy**: ~15 features per (question, candidate); a linear model and a small MLP trained with a LambdaRank-style pairwise loss weighted by ΔnDCG; query-grouped k-fold CV; permutation feature importance; weights exported to a small `.npz` | From scratch and explainable; microseconds per query; uses graded labels from ADR-0033; no new runtime dependency | Hand-built features cap the gain; needs enough labelled queries (pooled labels from ADR-0033 + the synthetic held-out set) |
| B. LightGBM LambdaMART | Usually the strongest tabular ranker; SHAP built in | New dependency (not approved); a library call rather than our own loss |
| C. Cross-encoder (fine-tuned MiniLM or bge-reranker) | Best ranking quality per candidate | ~50 candidates × 450 tokens per question is seconds of CPU on the free tier; would need onnxruntime or a paid instance |
| D. LLM listwise reranking (Haiku) | Strong, no training | One more API call per question, which goes against ADR-0031 |
| E. No reranker (RRF only) | Nothing to build | Leaves measurable quality on the table (R7 row) |

## Decision
A. The features are logged at retrieval time, so the training set grows from real traffic later.
Ablation row R7 = R6 + reranker. It ships only if dev nDCG@10 improves beyond the CI and p95 added
latency is < 20 ms.

## Consequences
- Good: a complete learning-to-rank story (features, labels, objective, grouped CV, importance)
  without a black-box library.
- Accepted: likely below LambdaMART's ceiling. That's fine for this scale, and B is a one-line
  swap if lightgbm is approved later.
- Revisit when: the reranker's gain is within noise. Then keep RRF in production and keep the
  analysis.
