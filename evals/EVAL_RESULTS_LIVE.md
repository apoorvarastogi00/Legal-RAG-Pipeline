# Live end-to-end eval: Legal RAG (BNS + BNSS)

Run on 2026-12-15 against the live app (Vercel frontend, Hugging Face Space backend),
generator `openai/gpt-oss-120b` on Groq, 35 questions from `evals/eval_questions.json`.
Each generated answer was graded by hand against the reference answer and expected sections.
An answer counts as correct only if it covers every expected section and states the law correctly.

## Summary

| Category | Correct | Accuracy |
|---|---|---|
| Single lookup | 10 / 12 | 83% |
| Multi-section | 7 / 10 | 70% |
| Cross-Act | 5 / 7 | 71% |
| Out of scope (should refuse) | 6 / 6 | 100% |
| **Overall** | **28 / 35** | **80.0%** |

Every in-scope answer used the Act-qualified citation format (BNS s.N / BNSS s.N).

## Misses

| # | Question | Expected | What it did |
|---|---|---|---|
| 8 | Max detention of an undertrial prisoner | BNSS s.479 | Answered remand limits from BNSS s.187 |
| 9 | How is an arrest made | BNSS s.43 | Cited BNSS s.48 and s.50 instead |
| 17 | Summary trials, second-class vs general | BNSS s.284, s.285 | Got s.284, used s.283 in place of s.285 |
| 20 | Non-bailable bail and High Court powers | BNSS s.480, s.483 | Got s.480, used s.482 in place of s.483 |
| 21 | Anticipatory bail and bond cancellation | BNSS s.482, s.492 | Got s.492, missed s.482 |
| 26 | Kidnapping to murder and right to a lawyer | BNS s.140, BNSS s.38 | Got s.140, said the corpus has no legal-representation rule |
| 29 | Officer committing for trial contrary to law; HC deciding place of trial | BNS s.259, BNSS s.206 | Cited BNS s.258 and BNSS s.520 |

Pattern: misses are mostly retrieval, where a neighbouring section outranks the right one,
and they cluster in multi-part questions where the second half loses out.

## All results

| # | Category | Result | Cited |
|---|---|---|---|
| 1 | lookup | correct | BNS s.103 |
| 2 | lookup | correct | BNS s.70 |
| 3 | lookup | correct | BNS s.303 |
| 4 | lookup | correct | BNSS s.35 |
| 5 | lookup | correct | BNSS s.96, s.97 |
| 6 | lookup | correct | BNSS s.39, s.40 |
| 7 | lookup | correct | BNSS s.40 |
| 8 | lookup | wrong | BNSS s.187 |
| 9 | lookup | wrong | BNSS s.48, s.50 |
| 10 | lookup | correct | BNSS s.47 |
| 11 | lookup | correct | BNSS s.58, s.187, s.78, s.170 |
| 12 | lookup | correct | BNSS s.478, s.480 |
| 13 | multi | correct | BNS s.305, s.306 |
| 14 | multi | correct | BNS s.103, s.104 |
| 15 | multi | correct | BNS s.101, s.105 |
| 16 | multi | correct | BNSS s.51, s.52, s.53, s.56 |
| 17 | multi | partial (wrong) | BNSS s.283, s.284, s.286 |
| 18 | multi | correct | BNSS s.75, s.82, s.83 |
| 19 | multi | correct | BNSS s.497, s.498 |
| 20 | multi | partial (wrong) | BNSS s.480, s.482 |
| 21 | multi | partial (wrong) | BNSS s.60, s.39, s.91, s.478, s.492 |
| 22 | multi | correct | BNSS s.355, s.356 |
| 23 | cross | correct | BNS s.103, s.104, BNSS s.49 |
| 24 | cross | correct | BNS s.303, BNSS s.35 |
| 25 | cross | correct | BNS s.64, s.65, s.70, BNSS s.184 |
| 26 | cross | partial (wrong) | BNS s.140 |
| 27 | cross | correct | BNS s.269, BNSS s.492 |
| 28 | cross | correct | BNS s.109, BNSS s.480 |
| 29 | cross | wrong | BNS s.258, BNSS s.447, s.520 |
| 30-35 | out of scope | refused (correct) | none |
