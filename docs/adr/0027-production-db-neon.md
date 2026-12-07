# ADR-0027: One production database on Neon (free tier)

- Status: Proposed (2026-12-07; hosting choice made by Gavin 2026-12-07)
- Work package: P2-K · Related: ADR-0003, ADR-0013, ADR-0014

## Context
Production is Render (web) + Render Postgres (users, watchlists, holdings, caches). RAG needs
pgvector ≥ 0.7 (≥ 0.8 preferred, ADR-0006) and ~150–200 MB. Render's free Postgres expires after a
fixed period (verify the current policy; the live DB may already be close to expiry), and
`init_db()` runs Alembic at boot, so the app won't start on a Postgres without the `vector`
extension.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Move everything to Neon** (one DB: app tables + KG + chunks) | pgvector available; free tier (~0.5 GB, verify current limits) doesn't expire; one connection string; joins across app + RAG data; branching gives a throwaway DB for migration rehearsal | Data migration of existing users (pg_dump → restore); compute autosuspends when idle (~0.5–1 s cold query, on top of Render's own cold start); storage cap needs the retention policy (ADR-0014) |
| B. Split: app data stays on Render, RAG on Neon | No user-data migration | Two engines and URLs; no cross-DB joins; Render free DB still expires; double the ops |
| C. Render paid Postgres (~$7/mo) with pgvector | One vendor | Recurring cost for a demo; Gavin chose free |
| D. Supabase free | pgvector; generous storage | Projects pause after inactivity, which is worse for a demo link on a resume |

## Decision
A. Cutover runbook (P2-K): Neon branch → `CREATE EXTENSION vector` → `alembic upgrade head` →
`pg_dump --data-only` of app tables from Render → restore → row-count check → seed KG → ingest
universe → relations → market facts → switch `DATABASE_URL` on Render → smoke test → keep the
Render DB untouched for 7 days as a rollback target.

## Consequences
- Good: one DB, no expiry, pgvector ≥ 0.8 available (verify `extversion` during cutover).
- Accepted: cold-start stacking on the free tiers; documented in the README with the first-request
  expectation.
- Revisit when: storage > 70% of quota, or Neon free-tier terms change.
