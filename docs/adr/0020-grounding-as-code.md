# ADR-0020: Grounding as code — number-level check, regenerate once, else abstain

- Status: Proposed (2026-12-07)
- Work package: P2-H · Related: ADR-0019, ADR-0022, ADR-0029

## Context
"Every answer is grounded in … its source filings rather than the model's parametric memory."
Prompting alone ("use only the search results") can't guarantee that. Wrong numbers are the most
damaging failure for a finance audience, and numbers can be checked mechanically.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Prompt-only grounding | Free | Unverifiable; the resume claim would rest on hope |
| B. Runtime LLM judge (NLI-style "is each sentence supported?") | Covers non-numeric claims | +1 model call per answer (cost, 2–5 s latency), non-deterministic, and it's a model grading a model inside the guarantee itself |
| C. **Deterministic numeric check**: every text block containing a number must carry ≥ 1 citation; every number must appear (after normalization: commas, `$`, `%`, `(x)` → −x, million/billion scaling, printed precision) in that block's `cited_text`, or equal a logged `calculate` output whose inputs are cited. Years, quarter labels, list numbers and citation markers are ignored. On failure: regenerate once with the failures listed; on a second failure: abstain (`INSUFFICIENT_EVIDENCE: …`) | Deterministic, fast (< 5 ms), unit-testable; catches the most damaging class of hallucination; failures are logged and countable | Doesn't verify non-numeric claims (covered only by citations + the eval's citation-support metric); normalization edge cases can cause false failures, so over-abstention must be measured |
| D. C + B on a sample of live traffic (offline) | Monitors non-numeric support without request latency | Extra cost; becomes part of P2-I's citation-support metric instead |

## Decision
C at request time; D's idea lives in the offline eval (citation support, judged on ≤ 300 sampled
citations per config). The regeneration re-sends the original user turn (evidence + question) and
then a **mid-conversation system message** (operator channel, supported on Haiku 5.5 and Sonnet 5.5)
that lists the unsupported numbers. That message must follow a user message, so the failed draft is
quoted inside it rather than appended as an assistant turn. This keeps the instruction separate from
user and evidence text and reuses the cached evidence prefix (ADR-0025).

## Consequences
- Good: "no uncited number reaches the user" is a property of the code, with a measured pass rate
  (first try / after regeneration) in the scorecard.
- Accepted: non-numeric claims are only as good as citation support; a regeneration roughly doubles
  latency and cost on the requests that need it.
- Revisit when: over-abstention on answerable dev items > 10% (fix normalization), or regeneration
  rate > 25% (fix the prompt).
