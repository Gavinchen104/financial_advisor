# ADR-0030: CI quality gates — ruff, coverage floor, eval smoke on label

- Status: Proposed (2026-12-07)
- Work package: P2-K · Related: ADR-0011, ADR-0029

## Context
The CI job is named "Lint & import check" but runs no linter, only an import smoke test. Coverage
is printed but not enforced. Nothing in CI exercises the answer path end to end. Reviewers often
read CI config to judge engineering maturity.

## Options
| Option | Pros | Cons |
|---|---|---|
| Lint A. **ruff (lint + format check), dev dependency, config in `pyproject.toml`; one autofix commit** | Fast (< 1 s); one tool replaces flake8/isort/black; industry default in 2026 | New dev dependency (needs sign-off); one noisy reformat commit (do it in its own PR so blame stays readable) |
| Lint B. ruff + mypy `--strict` on `src/rag` | Type errors caught early | Strict typing across the SDK surfaces is slow to adopt; better as a follow-up on `src/rag` only (non-strict) |
| Coverage A. **`--cov-fail-under` at the current measured level for `src/rag` (ratchet up, never down)** | Prevents silent erosion | A number to maintain; coverage ≠ quality |
| Answer-path A. **`@pg` integration test with a fake Anthropic client + committed fixture embeddings (no keys)**, plus a label-triggered workflow running 10 live dev questions on Haiku (≤ $0.10) | End-to-end in every CI run at $0; the live check is opt-in | The label workflow needs `ANTHROPIC_API_KEY` as a repo secret (eval workspace key, with the workspace spend limit as backstop) |

## Decision
Lint A + Coverage A + Answer-path A now; Lint B (mypy on `src/rag`, non-strict) as a stretch goal.
Rename the CI job to match what it does.

## Consequences
- Good: CI enforces what it claims; the answer path can't break silently.
- Accepted: one reformat PR; a repo secret for the opt-in live smoke.
- Revisit when: the suite takes > 5 minutes in CI (split jobs or cache harder).
