# ADR-0019: Citations through `search_result` blocks

- Status: Proposed (2026-12-07)
- Work package: P2-H · Related: ADR-0007, ADR-0009, ADR-0020

## Context
"Cites its source filings … so users can verify every claim." Each citation must point at a
specific passage (or KG fact / market snapshot) and show the exact text that supports the sentence.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. **Claude `search_result` content blocks** (`source` = EDGAR URL#section / `kg://edge/<id>` / `xbrl://…` / `market://…`, `title`, `content` = sentence/row-level text blocks, `citations.enabled`) | The API returns `search_result_location` citations with `cited_text` and block indices, so the model can't make up a quote; built for RAG with custom sources; uniform for filings, KG and market data | Whole-block granularity (so we split content into small blocks); citations can't be combined with structured outputs in one request; the citation setting must be the same for all results in a request |
| B. Prompt the model to write `[n]` markers and parse them | Works with any model | Markers can point at the wrong source; no `cited_text` span; we'd need our own span matching |
| C. Structured output `{answer, citations:[{n, quote}]}` + our own quote verification | Typed response | Model-written quotes need fuzzy verification; can't use native citations in the same request |
| D. `document` blocks with `char_location` citations | Native citations for plain text | Less natural for heterogeneous evidence (KG edges, market facts); search_result is the RAG-shaped API |

## Decision
A. Answers are cited text from `create()`. Structured outputs are used only for extraction, intent
and judging (CLAUDE.md rule). `answer.py` maps `search_result_index` → `Evidence` →
`{n, title, url, cited_text, kind}`.

## Consequences
- Good: citation chips can show the exact `cited_text` on hover; the grounding check (ADR-0020)
  compares numbers against `cited_text`, not against model-written quotes.
- Accepted: answer formatting is controlled by the prompt, not a schema.
- Revisit when: the API supports citations and structured outputs in the same request.
