# ADR-0026: Observability from `ask_log` + structured logs; OpenTelemetry deferred

- Status: Proposed (2026-12-07)
- Work package: P2-K · Related: ADR-0010, ADR-0022

## Context
Industry-level means we can answer "what's p95 latency, cost per day, abstention rate, and which
stage is slow?" without guessing. Today `ask_log` has tokens, cost, total latency and grounding
flags, but no per-stage timings, no request id and no record of which evidence was retrieved, so a
bad answer can't be replayed.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **`ask_log` as the system of record + loguru JSON logs**: add `request_id`, `timings` JSONB (resolve, embed, retrieve, graph, answer, grounding, total), `retrieval` JSONB (chunk ids + scores, KG ids), `cached`, `refusal_category`; a request-id middleware that puts the id in every log line and the response header; `scripts/ask_report.py` → p50/p95 latency per stage and model, $/day, abstention / regeneration / refusal / cache-hit rates | No new infra; SQL-queryable; any bad answer can be replayed from its evidence ids; the report is itself a portfolio artifact | Schema change (migration, needs sign-off); no live dashboard or alerting |
| B. OpenTelemetry traces (SDK spans) to a hosted backend (Honeycomb, Grafana Cloud free tiers) | Real tracing UI, standard instrumentation | Another account and secret; free-tier retention limits; more config than the traffic justifies today |
| C. Logs only | Zero schema work | Aggregates mean grepping JSON; no replay |

## Decision
A now. B is deferred, behind an env flag if added later. The instrumentation points (stage
timers) are the same, so adding OTel later is additive.

## Consequences
- Good: every README performance number comes from `ask_report.py` over real rows; debugging a bad
  answer starts from its stored evidence ids.
- Accepted: no alerting. The daily spend cap and Console workspace limits are the safety net.
- Revisit when: there's more than one service, or traffic where real-time alerting matters.
