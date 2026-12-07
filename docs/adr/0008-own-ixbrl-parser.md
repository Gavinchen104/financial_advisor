# ADR-0008: Own iXBRL → text parser with a measured section splitter

- Status: Accepted (2026-10-31; retroactive record 2026-12-07)
- Work package: P2-C · Related: ADR-0007

## Context
EDGAR primary documents are inline-XBRL HTML: hidden `ix:header` blocks, `display:none` facts,
tables built from spacer cells, and wildly inconsistent Item headings (title-only headings,
cross-reference indexes, "see page 58" pointers, wrapper primaries whose body is Exhibit 13).
The old brief fetch dropped all tables and truncated to 3,000 chars.

## Options
| Option | Pros | Cons |
|---|---|---|
| A. Own lxml-based cleaner + splitter with fixture tests | Full control of table→row rendering (keeps numbers next to labels); failure families measured on the real universe and fixed one by one; no new dependency | We maintain edge cases; new filer layouts may need new strategies |
| B. Open-source parsers (e.g. edgartools, sec-parsers, unstructured) | Less code; community fixes | Table output often loses row/column alignment; section detection is heuristic too and harder to patch; heavy dependency trees (`unstructured`) |
| C. Paid extraction API (e.g. sec-api.io Item extraction) | Best section accuracy, zero maintenance | Recurring cost and a key; vendor lock-in; weaker "built it" story |
| D. Plain-text EDGAR `.txt` full submission | Easy to get | Tables become unreadable; still need section splitting |

## Decision
A. Three strategies in order (Item headings → title-only headings → `full` fallback), coverage
guards (≥ 30% of a 10-K, ≥ 15% of a 10-Q), pointer-Item-8 rescue, sibling-document pull-in for thin
primaries.

## Consequences
- Good: 144/148 filings split (97%), measured on the real universe; every failure family has a
  fixture test.
- Accepted: GE (headings in page furniture) and IBM's 10-K fall back to `full`; still retrievable,
  just without section labels.
- Revisit when: the split rate drops below 95% on a refresh, or a new form type (8-K, 20-F) is added.
