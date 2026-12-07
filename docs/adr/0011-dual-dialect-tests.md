# ADR-0011: SQLite unit lane + Postgres `pg` lane

- Status: Accepted (2026-10-28; retroactive record 2026-12-07)
- Work package: P2-A · Related: ADR-0003, ADR-0030

## Context
The pre-RAG suite (106 tests then, 225 now) runs on SQLite in seconds. RAG needs pgvector,
tsvector, JSONB and halfvec, which SQLite lacks. CI must stay fast and must not need API keys.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Two lanes: SQLite for everything that doesn't touch RAG tables; `@pytest.mark.pg` against a pgvector service (compose locally, service container in CI) | The existing suite stays fast and keyless; real Postgres behaviour tested where it matters; `PG_TEST_URL` set + unreachable = fail, not skip, so CI can't go green by skipping | Dialect-aware migration (RAG tables are Postgres-only); some code paths are only covered in the pg lane; the compose DB doubles as dev DB, so pg tests must be hermetic |
| B. Everything on Postgres (testcontainers) | One dialect; prod parity | Docker needed for every test run (also inside the Claude Code sandbox, which can't reach Docker); slower; rewrites a working suite |
| C. Mock the DB in RAG tests | Fast | Tests SQL strings, not behaviour; misses pgvector/tsvector bugs, which are the risky part |

## Decision
A. pg tests run inside a rolled-back transaction and delete/filter their own rows (`pg_conn`,
`pg_session` fixtures).

## Consequences
- Good: 225 SQLite + 21 pg tests, both lanes green in CI (run 41266285772).
- Accepted: production runs Postgres, so SQLite-only coverage of shared code is weaker evidence.
  The prod DB move (ADR-0027) makes SQLite purely a test dialect.
- Revisit when: dialect workarounds start costing more than a testcontainers migration (> 3
  dialect-specific bugs in a month).
