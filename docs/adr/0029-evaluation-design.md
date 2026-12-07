# ADR-0029: Evaluation — FinanceBench subset + custom set, ablation, calibrated judge

- Status: Proposed (2026-12-07)
- Work package: P2-I · Related: ADR-0015, ADR-0016, ADR-0020, ADR-0021

## Context
Resume bullets are claims. An industry-level project backs them with a public benchmark, a
product-specific test set, an ablation that attributes gains to each component, and honest
uncertainty. Budget: ~$50 Claude in total (Gavin's choice), most of it here. Sampling parameters
can't be pinned on current models (ADR-0021), so run-to-run variance must be measured, not assumed
away.

## Options
| Option | Pros | Cons |
|---|---|---|
| Data A. **FinanceBench open sample, 10-K subset (112 questions / 64 filings / 31 companies), PDFs indexed page-by-page in a local-only corpus** | Public, cited in the literature, gold evidence pages, so retrieval recall is measurable | Older filings (PDF, not our HTML parser); n = 112 gives wide CIs; check the dataset license before use and don't redistribute PDFs |
| Data B. **Custom set (40)**: 15 relationship, 10 valuation (frozen `as_of`), 5 comparisons, 10 unanswerable; plus 5 adversarial advice prompts for the policy guard | Tests what Stockify actually claims (KG, valuations, abstention) | Hand-built by one person; gold answers need Gavin's review |
| Data C. Synthetic LLM-generated QA | Large n cheaply | Circular (model-written questions favour model-shaped answers); weak evidence in an interview |
| Grading A. **Deterministic numeric check first, then a Sonnet 5.5 judge via Batch (structured output, blind to config), calibrated against ~50 human labels (agreement + Cohen's κ ≥ 0.7)** | Scales; calibration makes it defensible | Same model family judging itself (bias), mitigated by blinding + κ + the numeric check |
| Grading B. Human-only | Gold standard | Hours per config; can't do a 4-config ablation |
| Stats A. **Dev/test split (seed 20261028), bootstrap 95% CIs (10k resamples), paired McNemar R1→R2→R3→R4, 3 repeats of R4 on dev for variance** | Separates signal from noise; paired tests fit the same-questions design | More runs (cost); small n may show "not significant", which we report as is |

## Decision
All three "A"/"B" choices above: FinanceBench 10-K subset + custom set, numeric check + calibrated
judge, the stats protocol. Configs R1 (vector) / R2 (hybrid) / R3 (+KG) / R4 (+grounding, shipped).
Headline on Sonnet 5.5, R4 also on Haiku 5.5. Test split runs are logged with a reason in
`PROGRESS.md`; tuning on test is forbidden (CLAUDE.md).

## Consequences
- Good: every README number points to a committed scorecard with run id, git SHA and n.
- Accepted: if an ablation step shows no significant gain, the README says so. That's still a strong
  interview story (honest measurement beats a cherry-picked number).
- Revisit when: the budget forces cuts. The lean path (ablation on Haiku, R4 only on Sonnet, no
  repeats) is pre-approved as the fallback.
