# ADR-0028: Merge to `main` behind `ASK_ENABLED` instead of a long-lived branch

- Status: Proposed (2026-12-07)
- Work package: P2-K · Related: ADR-0022, ADR-0027

## Context
`feat/rag` is 7 commits ahead of `main`; `main` hasn't moved since 2026-04-28, so the live demo and
the GitHub default branch show none of the RAG work. Reviewers and recruiters look at `main`. The
original plan merges only at the end (P2-J), which concentrates risk: migrations, deploy and the DB
move all land at once.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Keep `feat/rag` until everything is done (original plan) | `main` stays stable | Big-bang merge; nothing visible on the default branch for weeks; prod migrations untested until the end |
| B. **Merge after P2-H with `ASK_ENABLED=false` by default; then small PRs from `feat/*` branches to `main`** | Migrations and the Neon cutover are exercised early; the default branch shows the work; the UI hides Ask until the flag is on; rollback = flip the flag | Flag checks in router and UI; dormant code in prod for a while |
| C. Merge each package as it lands, no flag | Continuous | Half-built Ask visible to users |

## Decision
B. `/ask` returns 404 and the UI hides the Ask panel unless `ASK_ENABLED=true`. PRs from P2-K on
use the PR template (what, why, ADR links, test evidence, cost) and need CI green before merge.

## Consequences
- Good: lower-risk launch; the default branch tells the real story.
- Accepted: one more env var; the flag gets removed after launch (tracked in PROGRESS).
- Revisit when: Ask is launched and stable for 2 weeks, then remove the flag.
