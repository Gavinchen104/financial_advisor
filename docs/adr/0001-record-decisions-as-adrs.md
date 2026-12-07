# ADR-0001: Record architecture decisions as ADRs

- Status: Accepted
- Date: 2026-12-07 · Work package: — · Related: `docs/PROGRESS.md` → Decisions

## Context
P2-A … P2-C made ~20 decisions. They are recorded as one-line bullets in `PROGRESS.md`, which says
*what* was decided but rarely *what else was considered* or *what it costs*. This project is also an
interview artifact: a reviewer asking "why X over Y?" should find the trade-off written down,
with numbers, next to the code.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Keep the one-line log in PROGRESS.md | Zero overhead; already exists | No alternatives or downsides recorded; mixes trivia with architecture; hard to link to |
| B. ADRs in `docs/adr/` (MADR-style, one file per decision) | Industry-standard format; linkable; shows options + trade-offs; supersede instead of rewrite keeps history | ~15 min per decision; can drift from the code if nobody updates `Outcome` |
| C. Long design doc only | One place to read | Decisions get buried; editing it rewrites history; hard to point at one decision |

## Decision
B for significant decisions (threshold in `docs/adr/README.md`), A stays for small local ones.
Decisions already made are written up as *retroactive* ADRs (0002–0013) so the record is complete.

## Consequences
- Good: every interview "why" question has a written answer with alternatives and numbers.
- Accepted costs: writing time; each PR that implements a `Proposed` ADR flips it to `Accepted`
  and fills `Outcome` with what was measured.
- Revisit when: never, as long as the log is maintained.
