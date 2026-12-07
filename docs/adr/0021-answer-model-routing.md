# ADR-0021: Haiku 5.5 for anonymous, Sonnet 5.5 for signed-in; effort, refusals, fallbacks

- Status: Proposed (2026-12-07)
- Work package: P2-H · Related: ADR-0010, ADR-0020, ADR-0029

## Context
Public demo traffic must be cheap; signed-in users (and the headline eval numbers) should get the
better model. Facts checked against the Claude API reference on 2026-12-07:
- Haiku 5.5 is $0.10/$0.50 per MTok (≤ 100k-token prompts) with default effort `medium`.
  Sonnet 5.5 is $2/$10 with default effort `high`. Opus 5.5 is $4/$20.
- Thinking can't be disabled on Sonnet 5.5 (`{type:"disabled"}` returns 400; only `between_tools`
  turns it off). Thinking tokens are billed as output and count toward `max_tokens`.
- Forced `tool_choice` (`any`/`tool`) returns 400 on Sonnet 5.5, so `calculate` is offered with
  `auto` + `strict: true`.
- `temperature`/`top_p`/`top_k` are rejected on the current API version, so outputs can't be pinned
  and the eval measures run-to-run variance instead (ADR-0029).
- A `refusal` stop reason is possible. Sonnet 5.5 supports server-side `fallbacks: "default"`
  (beta `server-side-fallback-2026-07-01`). Haiku 5.5 has no server-side fallback, and Batch
  rejects the parameter.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Haiku 5.5 anonymous / Sonnet 5.5 signed-in** (env `ASK_MODEL_DEFAULT` / `ASK_MODEL_AUTHED`) | ~$0.004 vs ~$0.05 per answer; the demo can't burn credits; an incentive to sign up; both reported in the scorecard | Two behaviours to test; anonymous answers are measurably weaker (reported, not hidden) |
| B. Sonnet for everyone | Best answers everywhere | ~12× demo cost; the daily cap trips quickly |
| C. Haiku for everyone | Cheapest | Headline accuracy lower; no upgrade story |
| D. Opus 5.5 for signed-in | Strongest model | 2× Sonnet cost without evidence of an accuracy gap on this task |

## Decision
A, with: answers at `effort: "medium"` (set explicitly on both models), `max_tokens = 8000` (room
for thinking + a short answer; the existing one-shot `max_tokens` retry stays), intent and
extraction at `effort: "low"`. `stop_reason == "refusal"` → abstain with a neutral message and log
`stop_details.category`. Sonnet requests carry `fallbacks: "default"` (logged when a fallback
model served the answer). The tool loop appends `response.content` unchanged (thinking blocks
round-trip).

## Consequences
- Good: predictable per-tier cost; refusals can't crash the endpoint or return an empty answer.
- Accepted: effort is a cost/quality knob we tune on dev only. Sonnet `low` vs `medium` is one dev
  sweep (≈ $2).
- Revisit when: the dev sweep shows Haiku within the CI of Sonnet (then use Haiku for everyone), or
  Sonnet `low` matches `medium` (then lower it).
