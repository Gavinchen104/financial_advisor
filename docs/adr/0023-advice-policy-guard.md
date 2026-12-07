# ADR-0023: Deterministic advice-language guard + disclaimer on every answer

- Status: Proposed (2026-12-07)
- Work package: P2-H · Related: ADR-0016, ADR-0020

## Context
CLAUDE.md: never "buy / sell / hold / price target / should / recommend" language, and the
educational disclaimer is "non-negotiable, auto-appended". The original plan enforced this for
`/ask` only through the system prompt and a UI footer. Prompts drift, and a screenshot of an AI
saying "you should buy NVDA" is the worst-case incident for this product. Note: bare-word bans
misfire on filing language ("holders", "holds a 10% stake", "sell-through").

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Prompt-only (original plan) | Free | Not enforced; not testable |
| B. Reuse the brief eval's bare-word regex (`\bhold\b`, `\bsell\b`…) on answers | Exists already (`evals/checks.py`) | High false-positive rate on filing vocabulary; would abstain on correct factual answers |
| C. **Two-layer guard**: (1) intent `advice_request` ("should I buy…", "is X a good investment") returns a canned educational redirect with **no LLM call**; (2) a phrase-level output check on recommendation patterns (second-person imperatives such as "you should buy/sell", "we recommend", "price target", "strong buy", "rating of buy") → regenerate once with a system-message reminder, else replace with the redirect. Plus a `disclaimer` field in every `/ask` response, rendered by the UI | Enforced and unit-tested; cheap; few false positives because it targets recommendation phrasing, not finance words | Pattern list needs upkeep; adversarial phrasing can slip through (eval set includes 5 adversarial advice prompts to measure this) |
| D. LLM moderation call | Catches paraphrase | Cost + latency on every answer, non-deterministic |

## Decision
C. Adds one field (`disclaimer`) to the `/ask` response contract (sign-off: response schema).
Pattern list lives in `src/rag/policy.py` with tests for both violations and allowed filing
vocabulary.

## Consequences
- Good: a policy violation needs two independent failures (prompt + guard), and the guard is tested.
- Accepted: some adversarial paraphrase may pass. The eval reports the guard's hit rate and false
  positives on the custom set.
- Revisit when: any violation shows up in `ask_log` review, or false positives > 2% of answerable
  dev answers.
