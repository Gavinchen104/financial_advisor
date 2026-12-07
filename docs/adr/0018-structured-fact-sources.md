# ADR-0018: XBRL companyfacts for fundamentals, yfinance snapshots for market data

- Status: Proposed (2026-12-07)
- Work package: P2-D, P2-E · Related: ADR-0013, ADR-0020

## Context
Valuation questions ("Is NVDA's P/E high vs. AMD?") need exact fundamentals (EPS, revenue, net
income) per period and a current price. Text retrieval is unreliable for exact numbers across
periods, and the grounding check (ADR-0020) needs a citable source for every number.

## Options
| Option | Pros | Cons |
|---|---|---|
| Fundamentals A. **SEC XBRL `companyfacts` API** → `kg_facts` (`source='xbrl'`, accession, fiscal period) | Free, official, machine-readable, tied to the same accession we cite; multi-year history for trend questions | Concept aliasing (`Revenues` vs `RevenueFromContract…`); duration vs. instant period matching; restated comparatives must be excluded |
| Fundamentals B. LLM extraction from statement tables | No concept mapping | Costly, error-prone on numbers, nothing to verify against |
| Fundamentals C. Paid fundamentals API (FMP, Polygon) | Clean normalized data | Key + cost; numbers not traceable to an EDGAR accession |
| Market A. **yfinance daily snapshot** → `kg_facts` (`source='yfinance'`, `fiscal_period='snapshot'`, `as_of`) | Already used by the app; free; P/E, market cap, 52-week range in one call | Unofficial and occasionally flaky (known limitation in CLAUDE.md); Yahoo's terms restrict commercial use, which is fine for an educational demo but a blocker for a paid product |
| Market B. Polygon / Alpha Vantage / FMP free tiers | Official APIs | New keys; tight free-tier rate limits; different numbers from the rest of the app |

## Decision
XBRL `companyfacts` for fundamentals (concept map in plan Appendix C, coverage table printed per
run) and yfinance snapshots for market data, refreshed daily and on demand when older than 24 h.
Valuation answers compute ratios with `calculate` from cited inputs, e.g. P/E = price ÷ diluted EPS,
with both inputs cited.

## Consequences
- Good: every number in a valuation answer traces to an accession or a dated market snapshot.
- Accepted: yfinance outages degrade valuation answers to "market data unavailable as of …"; the
  market source must be swapped before any commercial use.
- Revisit when: snapshot failures > 5% of daily refreshes, or the product starts charging money.
