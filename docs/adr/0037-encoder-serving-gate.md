# ADR-0037: Serve the fine-tuned encoder only if it wins, and without new runtime dependencies

- Status: Proposed (2026-12-07; onnxruntime not approved on 2026-12-07)
- Work package: P2-L4 · Related: ADR-0009, ADR-0035, ADR-0039

## Context
If the fine-tuned model is used in production, every question has to be embedded by it at request
time, inside a 512 MB Render instance with a fraction of a CPU. torch can't go in the production
image (it's several hundred MB), and onnxruntime wasn't approved. The documents themselves are
embedded offline (on the Mac), so only the query side has to run in production.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Our own numpy inference**: a WordPiece tokenizer (bge's `vocab.txt`) and the BERT encoder forward pass (embeddings, 12 layers of attention + GELU FFN, LayerNorm, CLS pooling, L2 normalization) in numpy, which is already a dependency | No new dependency; demonstrates understanding of the transformer encoder end to end; tiny code surface (~300 lines) | Must match the reference model exactly. Mitigations: a local parity test against sentence-transformers (cosine ≥ 0.9999 on 200 queries) and a CI parity test against fixtures from a tiny random-init BERT. ~130 MB of RAM in fp32; slower than ONNX (estimate 0.2–0.4 s per query on the free CPU, to be measured). |
| B. onnxruntime + tokenizers | Industry-standard, fast, int8 quantization | New runtime dependencies (not approved); not "built" |
| C. torch in production | Simple | Image and RAM far over budget |
| D. Hosted inference endpoint | No local compute | Rented again, which defeats ADR-0031; another account and bill |
| E. Offline-only: our model in the eval, Gemini in production | Zero serving risk | The live system doesn't use what we built |

## Decision
**Gate first:** serve the fine-tuned model only if, on dev, it beats Gemini on nDCG@10 by more
than the CI half-width, or matches it within the CI. If it passes, use A (re-embed the corpus
locally into a separate `embedding_ft halfvec(384)` column with its own HNSW index, record the model
id per column, and never mix models in one index). If it fails, use E and report the comparison.
B stays available if Gavin later approves it. Weights are downloaded at image build from a release
asset with a pinned SHA-256.

## Consequences
- Good: production can't regress to a worse retriever, and no new runtime dependency lands.
- Accepted: if A ships, query-embedding latency and RAM must be measured on Render before
  `ASK_ENABLED` traffic moves to it (`results/ops_report.md`). A schema change (new column) needs
  sign-off.
- Revisit when: RAM headroom < 100 MB or query embedding p95 > 500 ms on Render. Then ask for B.
