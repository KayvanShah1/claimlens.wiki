# Detailed Evaluation Results

## Submission baseline

On December 14, 2026 the local checker matched **27/32 reviewed verdicts (84.38%)**, with zero false supports. The first three assessment answers passed all five reviewed claims. IKEA contributed 19/23 and the standalone policy contributed 3/4.

Starting from the answers, MiniLM matched 11/17 complete verdict sequences. Groundedness MAE was 0.0637 on reviewed claims and 0.1422 after extraction. The hosted rerun matched 5/5 assessment and 23/23 IKEA reviewed verdicts but omitted two post-shipment conditions during extraction. See the [submission report](https://github.com/KayvanShah1/claimlens/blob/main/docs/EVALUATION.md#submission-results) for the five local misses and reproduction instructions.

The original standalone regression in `tests/fixtures/standalone/` illustrates how accuracy and groundedness differ. The [IKEA US walkthrough](https://github.com/KayvanShah1/claimlens#verify-a-standalone-answer) is a separate demo. The exact unopened-product rule scored 0.9912 for entailment. A customized-product exclusion scored 0.9316 for contradiction even though the claim never specified a customized item. Both exceeded 0.75. The conservative result was `NEEDS_REVIEW`, while the expected verdict remains `SUPPORTED`. Three of four labels were correct, but only one claim counted as supported instead of two.

## Historical comparison

The December 13 run below predates sentence selection for raw references. It recorded 23/23 reviewed IKEA verdicts with Groq and 22 extracted claims. The development set is small and informed implementation decisions.

## Methodology

The [evaluator](https://github.com/KayvanShah1/claimlens/blob/main/evals/src/evals/evaluator.py) makes two passes per case. First, it verifies manually reviewed claims directly against inline references or the indexed document. Second, it checks the original answer and optional question end to end. Indexed cases validate the source document hash against the manifest and, when supplied, the pinned case hash. Optional G-Eval compares extracted claims with reviewed claims. For a local checker, the separate hosted judge can also label reviewed claims; this verdict-judge pass is omitted when the checker itself uses Groq.

```mermaid
flowchart TB
    C["Reviewed example + designated reference"] --> A["Reviewed claims"]
    C --> B["Original answer + question"]
    A --> V["Verification only"]
    B --> E["End-to-end checker"]
    A --> M["Reviewed labels and evidence"]
    V --> S["Metrics"]
    E --> S
    M --> S
    E -.-> J["Optional extraction G-Eval"]
    A -.-> J
```

| Metric | Interpretation |
| --- | --- |
| Reviewed accuracy | Correct verdicts divided by reviewed claims |
| Macro F1 | Mean class F1 over observed and expected label union |
| Exact extraction F1 | Case-folded, whitespace-normalized claim text; punctuation and duplicate counts retained |
| Citation hit rate | Expected excerpt in selected evidence, among claims with reviewed excerpts |
| Groundedness MAE | Mean absolute difference in per-answer supported-claim fraction |
| Expected verdict sequence | Ordered labels, including number of claims; can miss semantic rewrites |
| G-Eval | Rubric-based extraction quality score, not claim accuracy |
| Checker latency | Extraction, retrieval and verification per answer; excludes separate reviewed pass and judge |

The [metrics code](https://github.com/KayvanShah1/claimlens/blob/main/evals/src/evals/metrics.py) defines the scoring. The cases informed development, and all 13 indexed answers have groundedness scores. The judge uses the same provider family as extraction; replay scores vary.

## Standalone assessment

The [three handwritten cases](https://github.com/KayvanShah1/claimlens/blob/main/evals/datasets/cases.json) require no index.

| Case | Answer assertions | Expected verdicts | Groundedness |
| --- | --- | --- | ---: |
| Supported | Unopened lamp return with receipt within 30 days | S | 100% |
| Unsupported | A returned lamp earns 100 loyalty points | U | 0% |
| Mixed | 30-day returns, free shipping, refund in 48 hours | S C U | 33.33% |

Both Groq runs and MiniLM returned all five expected reviewed verdicts, with exact extraction F1 1.000. DeBERTa got 3/5: it marked the 30-day rule unsupported and the absent refund timing contradicted in the mixed example.

## Indexed IKEA evaluation

The [13 indexed cases](https://github.com/KayvanShah1/claimlens/blob/main/evals/datasets/ikea_cases.json) span seven source documents. There are 11 supported, seven contradicted and five unsupported reviewed claims; no reviewed needs-review cases are present.

| Run | Reviewed correct | Accuracy | Macro F1 | Citation hits | Exact extraction F1 | G-Eval mean | Groundedness MAE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Groq | 23/23 | 100% | 1.000 | 18/18 | 0.667 | — | 0.000 |
| Groq + G-Eval | 23/23 | 100% | 1.000 | 18/18 | 0.667 | 0.915 | 0.000 |
| Local MiniLM INT8 | 19/23 | 82.61% | 0.813 | 14/18 | 0.636 | — | 0.167 |
| Local DeBERTa FP32 | 18/23 | 78.26% | 0.601 | 13/18 | 0.636 | — | 0.154 |

DeBERTa predicted needs-review once, adding a fourth observed class with zero F1. It has lower groundedness MAE than MiniLM despite fewer correct verdicts because groundedness only counts supported claims.

| Extraction | Exact matches | Produced | Reviewed | Precision | Recall | Expected verdict sequence |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Groq, both runs | 15 | 22 | 23 | 68.18% | 65.22% | 12/13 |
| Sentence + MiniLM | 14 | 21 | 23 | 66.67% | 60.87% | 8/13 |
| Sentence + DeBERTa | 14 | 21 | 23 | 66.67% | 60.87% | 7/13 |

The judged Groq run scored 1.0 on 11 answers and 0.4 and 0.5 on the other two, giving a mean rubric score of 0.915.

### Per-case results

S = supported, C = contradicted, U = unsupported, R = needs review. Expected / Groq reviewed compares the same reviewed claims; the last two columns use Groq's own extraction in the judged run. Document IDs omit `IKEA-US-`.

| Case | Doc | Expected / Groq reviewed | MiniLM reviewed | DeBERTa reviewed | Groq end to end | G-Eval |
| --- | --- | --- | --- | --- | --- | ---: |
| `unopened_return_window` | 009 | S | S | R | S | 1.0 |
| `opened_return_window` | 010 | S | S | S | S | 1.0 |
| `planning_studio_return` | 010 | C | C | C | C | 1.0 |
| `planning_studio_prohibition` | 010 | S S | S S | S S | S | 0.4 |
| `return_loyalty_points` | 010 | U | U | U | U | 1.0 |
| `custom_countertop_context` | 009 | C | C | C | C | 1.0 |
| `return_shipping_exception` | 135 | S S | S S | S S | S S | 1.0 |
| `refund_processing_time` | 011 | S | S | S | S | 1.0 |
| `digital_gift_cards` | 174 | S C | U U | U U | S C | 1.0 |
| `assembly_service` | 108 | C U | C U | C U | C U | 1.0 |
| `afterpay_schedule` | 154 | S C U | C U U | C S U | S C U | 1.0 |
| `cancellation_after_shipment` | 135 | C S U | C S U | C S U | C S U | 0.5 |
| `store_mobility_aids` | 011 | U S C | U S C | U S C | U S C | 1.0 |

### Where extraction failed

**Merged restrictions.** In `planning_studio_prohibition`, the answer ruled out returns at two distinct types of location. The extractor retained the joint assertion instead of making two independently verifiable claims. Both expected restrictions had rank-one evidence. One supported claim out of one and two out of two both score 100% groundedness.

**Lost conditions.** In `cancellation_after_shipment`, the first extracted claim retained the post-shipment condition but the second and third refund claims did not. The verdicts still followed C, S, U and groundedness stayed at 33.33%, even though the claims no longer expressed their original scope.

Exact matching can also be overly strict: three otherwise matching Afterpay assertions omitted final punctuation and counted as zero exact matches, while G-Eval scored the answer 1.0. Neither exact matching nor a single LLM judge is sufficient on its own.

## Evidence retrieval

A read-only check joined recorded candidate IDs to stored passage text and found the first passage containing each reviewed excerpt.

| Measure | Result |
| --- | ---: |
| Expected excerpt at rank one | 17/18 (94.44%) |
| Expected excerpt by rank two | 18/18 (100%) |
| Expected excerpt by rank ten | 18/18 (100%) |
| Candidates per reviewed claim | 5–10 |
| Out-of-document candidates across four expanded runs | 0 |

Only `custom_countertop_context` needed rank two; all six evidence-bearing claims in the three new cases ranked first. Unsupported claims have no reviewed excerpt and are excluded from this retrieval denominator. Additional probes needed ranks three and five (see [Experiments and Model Selection](Experiments-and-Model-Selection)).

Both local models missed gift-card expiry and reloadability and two Afterpay timing claims despite retrieval containing the expected excerpts. DeBERTa also marked the unopened-return claim for review. Sentence selection may discard useful text; NLI may misread correctly selected text.

## Latency and token usage

Checker times are milliseconds per answer and exclude the separate reviewed pass and optional judge. Token counts include both checker passes; judge usage is tracked separately. No provider calls are counted for local-only runs.

| Dataset / run | Mean | p50 | p95 | Checker input / output tokens | Judge input / output tokens |
| --- | ---: | ---: | ---: | ---: | ---: |
| Assessment · MiniLM | 150 | 11 | 392 | — | — |
| Assessment · DeBERTa | 30 | 20 | 51 | — | — |
| Assessment · Groq | 2,274 | 1,909 | 3,231 | 9,421 / 2,844 | — |
| Assessment · Groq + G-Eval | 2,739 | 2,579 | 3,640 | 9,421 / 2,803 | 1,851 / 620 |
| IKEA · MiniLM | 54 | 42 | 100 | — | — |
| IKEA · DeBERTa | 119 | 113 | 205 | — | — |
| IKEA · Groq | 2,979 | 2,469 | 4,633 | 132,833 / 16,331 | — |
| IKEA · Groq + G-Eval | 2,815 | 2,641 | 4,016 | 133,210 / 16,810 | 8,772 / 2,766 |

The judged IKEA run used 141,982 input and 19,576 output tokens in total. Average checker time consisted of about 964 ms extraction, 33 ms retrieval and 1,818 ms Groq verification. Whole CLI wall time was 78.02 s judged and 66.79 s unjudged. Independent calls and initialization vary; the lower observed checker latency with judging does not imply that judging speeds up the checker.

## Reproduction and interpretation

From the repository root:

```bash
uv sync --all-packages
uv run --package evals claimlens-eval --offline
uv run --package evals claimlens-eval --cases evals/datasets/ikea_cases.json --offline
uv run claimlens --reference tests/fixtures/standalone/policy.txt --answer-file tests/fixtures/standalone/answer.txt --offline --json
```

Configure Groq and omit `--offline` to use hosted checking. To enable optional judging, install extras (`uv sync --all-packages --all-extras`) and add `--judge`; this requires Groq even with local checking. Indexed evaluation requires the corresponding local reference snapshot and index. A fresh crawl may differ from pinned hashes. DeBERTa comparisons require its compatible FP32 ONNX model configuration rather than the default quantized MiniLM artifact.

A partial diagnostic run completed only ten of thirteen cases after invalid generated citations. It is excluded from the completed-run tables; failed verdicts within completed runs are retained. The completed unjudged Groq run preceded the final per-claim citation guard, while the judged run included it. The table does not imply all rows use identical guard versions.

Source evidence: the repository's historical evaluation report and reviewed case files; raw local JSON and diagnostic records remain outside the Wiki. The historical tables retain their original denominators.
