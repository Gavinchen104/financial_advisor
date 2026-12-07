# ADR-0010: Layered spend controls — dry-run, per-process budget, daily cap, workspaces

- Status: Accepted (2026-10-28; retroactive record 2026-12-07)
- Work package: P2-A · Related: ADR-0021, ADR-0029

## Context
Total budget is ~$50 Claude + ~$2 Gemini for build + eval, then a public endpoint that anyone can
hit. A runaway loop or a scraped `/ask` must not drain the credits.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Provider-side limits only (Console workspace limits) | Hard stop enforced by Anthropic | Coarse (monthly); a stop takes down the demo; doesn't cover Gemini; no pre-flight estimate |
| B. Layered: `--dry-run` estimates (exact `count_tokens` for Claude, chars/4 for embeddings) + `--max-usd` per-process `Budget` that refuses a call whose worst-case cost would cross the cap + `ASK_DAILY_USD_CAP` from `ask_log` + rate limits + separate `stockify-eval` / `stockify-prod` workspaces | Each layer catches a different failure (bad estimate, runaway job, abusive traffic, misconfigured key); pre-flight numbers for every paid step | More code to maintain; the worst-case reservation (full `max_tokens`) can refuse calls that would have fit |
| C. No controls, watch the bill | No code | One bug can spend the month's credits |

## Decision
B. Every paid command supports `--dry-run` and `--max-usd`; the spend log in `PROGRESS.md`
records estimate → actual for every paid run.

## Consequences
- Good: no paid step runs without an estimate; the public endpoint degrades to a friendly 429
  instead of an outage.
- Accepted: embedding cost is an estimate (the Gemini API returns no usage for `embed_content`).
- Revisit when: estimates and invoices differ by > 25%.
