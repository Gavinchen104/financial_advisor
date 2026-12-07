# ADR-0036: Synthetic training pairs with leakage and false-negative controls

- Status: Proposed (2026-12-07)
- Work package: P2-L3 · Related: ADR-0017, ADR-0033, ADR-0035

## Context
Fine-tuning needs (question, relevant passage, hard negatives) triples from financial filings, and
there are no labelled ones. Interviewers probe exactly here: leakage into the eval, and "negatives"
that are actually correct (10-K and 10-Q filings repeat the same facts).

## Options
| Option | Pros | Cons |
|---|---|---|
| Source A. **LLM-generated questions per passage**: Claude Haiku via Batch with structured output `{question, answer_quote}`; keep a pair only if `answer_quote` is a verbatim substring of the passage (same check as ADR-0017) and the question names a company, metric or entity (no generic "What are the risks?") | Cheap (≈ $1–2 for ~10–15k pairs); answerability verified in code; scales to every section type | Synthetic phrasing differs from real users; mitigated by evaluating on human-written questions (custom set, FinanceBench) as well |
| Source B. Human-written pairs | Realistic | Far too slow for thousands of pairs |
| Source C. Weak supervision from structure (section titles as queries) | Free | Teaches the model to match headings, not questions |
| Negatives A. **Mined hard negatives**: top-k from our BM25 and the untuned encoder, minus the positive; then **false-negative filtering**: drop candidates with high similarity to the positive (near-duplicates across 10-K/10-Q) or that contain the `answer_quote`; Haiku checks a sample of 200 to estimate the false-negative rate before and after filtering | Hard negatives are what make contrastive fine-tuning work; filtering is measured, not assumed | Thresholds need tuning; some true negatives get dropped |
| Negatives B. In-batch negatives only | Simplest | Easy negatives teach little in a domain where many passages look alike |

**Leakage rules (enforced in code, with a test):**
1. Split by **ticker**: ~70% train / ~30% held-out, stratified by sector. Questions are generated
   only from train tickers' passages.
2. Never generate from a passage that is gold evidence in any eval set. Near-duplicates of eval gold
   (high cosine under the untuned model) are also dropped from training.
3. FinanceBench filings are never used for training. FinanceBench stays the out-of-distribution test.
4. Hyperparameters and filters are tuned on dev only.

## Decision
Source A + Negatives A + the leakage rules. `results/train_data.md` reports pairs generated → kept
per filter, the false-negative estimate, and the split by ticker.

## Consequences
- Good: every leakage and false-negative question has a written, tested answer.
- Accepted: synthetic-question bias. The custom set and FinanceBench (human-written) are the checks.
- Revisit when: the fine-tuned model wins on the synthetic held-out set but not on human-written
  questions. That's the overfitting-to-the-generator signal, and the fix is more diverse
  generation prompts.
