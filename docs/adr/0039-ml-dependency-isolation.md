# ADR-0039: ML dependencies isolated in an `ml` group; production image without dev deps

- Status: Accepted (torch + sentence-transformers approved by Gavin 2026-12-07 for training only;
  onnxruntime, tokenizers, lightgbm not approved)
- Work package: P2-K (Dockerfile), P2-L3 … L5 · Related: ADR-0030, ADR-0035, ADR-0037, ADR-0038

## Context
Training needs torch (several hundred MB) and sentence-transformers. Production runs in a 512 MB
Render instance. Review finding (F14): the Dockerfile runs `uv sync --frozen`, which installs uv's
default `dev` group, so the production image already ships pytest, pymupdf and the other test
tools. `uv run` in `CMD` would also re-sync dev dependencies.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Add torch to `[project].dependencies` | Simple | Huge image; RAM risk; violates the production budget |
| B. Put training deps in the `dev` group | One group | `dev` is installed by default, including in the current Docker image |
| C. **A separate `ml` dependency group** (`uv sync --group ml` to train); Dockerfile uses `uv sync --frozen --no-dev` and `uv run --no-sync`; tests that need torch are marked `@pytest.mark.ml` and skipped when it's absent | Production never sees torch; CI stays fast; the training environment is reproducible from `uv.lock` | One more group to remember (documented in CLAUDE.md and the README) |
| D. Training in a separate repo or Colab notebook only | Total isolation | Splits the story and the code; training not reproducible from this repo |

## Decision
C. The encoder and reranker run in production on numpy only (ADR-0037, ADR-0038). The production
image is also slimmed by dropping the `dev` group (F14, done in P2-K).

## Consequences
- Good: a smaller, cleaner production image even before Phase 2.
- Accepted: ML tests run locally (with the `ml` group installed); CI covers the numpy inference
  paths with tiny fixtures.
- Revisit when: a CI job for training regressions is wanted (a separate opt-in workflow).
