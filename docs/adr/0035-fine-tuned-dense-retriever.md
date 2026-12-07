# ADR-0035: Fine-tune bge-small with our own contrastive training loop

- Status: Proposed (2026-12-07)
- Work package: P2-L4 · Related: ADR-0005 (amended), ADR-0031, ADR-0033, ADR-0036, ADR-0037, ADR-0039

## Context
The dense retriever is the core learned component of RAG. ADR-0031 makes it ours. The model has to
be trainable on an Apple Silicon Mac (or free Colab), and if it's served, its query encoder has to
fit next to the app in 512 MB (ADR-0037). torch + sentence-transformers are approved for training
only (2026-12-07).

## Options
| Option | Pros | Cons |
|---|---|---|
| Base A. **`BAAI/bge-small-en-v1.5`** (33M params, 384-d, 512-token input; MIT-licensed per its model card, verify before release) | Strong small retriever; trains in minutes to hours on a laptop; query encoder small enough to serve | Lower ceiling than larger models |
| Base B. `bge-base-en-v1.5` (110M, 768-d) | Higher ceiling | ~3× training time; too heavy to serve comfortably in 512 MB without ONNX |
| Base C. Train an encoder from random initialization | Literally from scratch | Needs orders of magnitude more data and compute; would lose to any pretrained model. No one does this for a domain retriever. |
| Loop A. **Our own training loop in torch**: InfoNCE over in-batch negatives + 1–3 mined hard negatives per query, temperature tuned on dev (the BGE recipe uses ~0.02), bge's query instruction prefix kept, AdamW with warmup, early stopping on dev nDCG@10 | We can explain and modify every line (loss, negatives, temperature); no Trainer extras (`datasets`, `accelerate`) | We own the bugs. Mitigated by one reference run with sentence-transformers' built-in `MultipleNegativesRankingLoss`, which must land within the CI of our loop. |
| Loop B. sentence-transformers Trainer only | Less code | Black box for the interesting part; extra dependencies |

## Decision
Base A as the candidate for production, plus Base B fine-tuned once as an upper-bound comparison.
Loop A, with the library loss as a sanity check. Report on dev, then once on test:
untuned bge-small vs. fine-tuned bge-small vs. fine-tuned bge-base vs. Gemini vs. our BM25,
per query set (held-out synthetic, custom, FinanceBench as out-of-distribution). The trained model
is versioned (`models/bge-small-stockify-v1`, weights published as a release asset, not in git)
with a model card listing data, splits, metrics and limits.

## Consequences
- Good: the strongest available answer to "how would you improve retrieval?" — measured.
- Accepted: our 33M model may not beat Gemini. "Beats its base by X and reaches Y% of Gemini at
  zero per-query cost" is still a strong, honest result.
- Revisit when: fine-tuned bge-small trails Gemini by more than the CI width while bge-base doesn't.
  Then reconsider ONNX serving for bge-base (needs onnxruntime approval, ADR-0037).
