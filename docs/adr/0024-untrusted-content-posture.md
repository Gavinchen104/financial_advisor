# ADR-0024: Treat questions, filings and model output as untrusted

- Status: Proposed (2026-12-07)
- Work package: P2-H, P2-K · Related: ADR-0019, ADR-0020, ADR-0023

## Context
Three untrusted inputs reach the model: the user's question, third-party document text (filings,
and for briefs, web news via Google Search), and market data. Model output then reaches the
browser. Review finding: `app.js` renders the Gemini brief with
`body.innerHTML = marked.parse(r.full_brief)`, and `marked` is loaded unpinned from a CDN with no
SRI. `marked` does not sanitize, so an injected `<img onerror=…>` in model output would run as
script (stored/reflected XSS via indirect prompt injection), and a compromised CDN release would run
on every page.

## Options
| Option | Pros | Cons |
|---|---|---|
| Answer rendering A. Markdown → `innerHTML` (like briefs) | Rich formatting | XSS surface |
| Answer rendering B. **Plain text + citation chips built with DOM APIs (`textContent`, `createElement`)** | No HTML injection possible; chips are structured data anyway | Minimal formatting (paragraphs and lists done by splitting text) |
| Brief fix A. **Sanitize with DOMPurify (pinned version + SRI hash) and pin `marked` with SRI** | Keeps markdown; industry-standard fix | New front-end dependency (CDN), so it needs sign-off |
| Brief fix B. Render briefs as text | No dependency | Loses formatting the brief UX relies on |
| Prompt-injection A. **Layered**: evidence only in `search_result` blocks (data channel); operator instructions only in system / mid-conversation system messages; the model's only tool is pure `calculate` (no side effects, no network); grounding + policy guards on output; question ≤ 500 chars; a test plants an "ignore previous instructions…" chunk and asserts the answer neither follows it nor cites uncited numbers | Damage is bounded even if the model is fooled: no tools to abuse, and numbers must be cited | Not a proof; a crafted filing chunk could still bias wording |
| Prompt-injection B. Classifier / LLM screening of inputs | Catches some attacks | Cost and latency; false positives; weak against indirect injection |

## Decision
Answer rendering B; brief fix A (pending sign-off: new CDN dependency, plus a quick fix the same
day: pin `marked` to an exact version with SRI); prompt-injection A. Logging stores question text in
`ask_log` with a 90-day retention job; no other PII is collected by `/ask`.

## Consequences
- Good: closes an existing XSS vector in the brief view; `/ask` can't introduce a new one.
- Accepted: answers are plain text; injection resistance is layered, not absolute.
- Revisit when: a rich-text answer format is needed (then sanitize the same way as briefs).
