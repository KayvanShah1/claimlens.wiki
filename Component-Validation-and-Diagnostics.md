# Component Validation and Diagnostics

The development checks isolated provider connectivity, extraction, retrieval, NLI and aggregation. They established behavior on exercised inputs, not a guarantee of production robustness. Two distinct failure modes emerged: local NLI could misread correct evidence, and hosted extraction could change the assertion before verification.

## Environment and provider checks

Recorded versions: Python 3.14.6, LanceDB 0.42.1, FastEmbed 0.9.1, ONNX Runtime 1.32.0, DeepEval 4.3.7 and Pydantic 2.14.4.

| Check | Recorded observation |
| --- | --- |
| Workspace | `uv sync --all-packages --all-extras` and `uv lock --check` succeeded |
| Connectivity / schema | Live text and strict structured responses returned READY; GPT-OSS-120B sampled with two credentials, GPT-OSS-20B with one |
| Rotation / fallback | Live extraction used another credential; a controlled test simulated HTTP 401 and connection failure before recovery |
| Usage | Four successful probe responses: 725 input / 247 output tokens; initial request 0.89 s |
| DeepEval adapter | Sync text and async structured requests worked; three independent judgments matched reviewed outcomes |
| G-Eval sensitivity | Correct extraction scored 1.0; changed deadline and two omitted facts scored 0.1; five calls, 2,412 input / 1,430 output tokens, 4.79 s |

Only a subset of provider routes was exercised. No credential values or raw provider responses are included here.

## Extraction probes

| Probe | Observation |
| --- | --- |
| `context_atomic` | Short affirmative answer became three assertions on customized sofa return, pickup and refund; early output lost transaction context |
| `atomic` | Price and weight were separated |
| `pronouns` | Revised prompt resolved lamp warranty and accidental-damage exclusion; early output retained an unresolved pronoun |
| `numerical` | Retained 5–7 business days and a $10 per-item charge |
| `conditions_exceptions` | Kept receipt requirement and customization exception with the return rule |
| `negation` | Retained unopened-item qualifier in customized-sofa prohibition |
| `ambiguous` | Chair/table ambiguity flagged; later retest produced two ambiguous claims from one pronoun |
| `question_assumptions` | Kept contact instruction without treating question assumptions as facts |
| `no_facts` | Non-factual answer produced zero claims |

A fabricated source excerpt was rejected by application validation. Passing this check does not establish semantic completeness; the final extractor still made the two errors documented in [Detailed Evaluation Results](Detailed-Evaluation-Results#where-extraction-failed).

## Retrieval probes

Each query used the existing index and cached BGE model, with a limit of five. Document IDs omit `IKEA-US-`.

| Reference | Topic | Hits | First chunk | RRF | Time | Observation |
| --- | --- | ---: | --- | ---: | ---: | --- |
| 010 | Planning Studio / Pick Up Point returns | 5 | `010:2:0` | 0.03252 | 262.7 ms | First two hits contained prohibition |
| 010 | Open product return window | 5 | `010:1:0` | 0.03279 | 17.5 ms | First hit contained 180-day rule |
| 002 | Delivery services | 5 | `002:1:0` | 0.03126 | 15.9 ms | Delivery overview |
| 002 | Planning Studio returns | 5 | `002:10:0` | 0.03178 | 15.8 ms | General help, no other reference leaked |
| 245 | General policy | 1 | `244:0:0` | 0.03279 | 97.9 ms | Canonical gift-wrapping FAQ |

Unknown document IDs were rejected. Similar RRF scores on relevant and generic passages illustrate why ranking is not semantic verification.

## Quantized ONNX inference

MiniLM INT8 initialization took 11.60 s in the recorded CPU probe. Native class order was contradiction, entailment, neutral. The table below uses entailment (E), contradiction (C), neutral (N) for both probabilities and raw logit triples.

The first three claims share a reference allowing 30-day returns and charging $10 for shipping. The fourth uses a customized-sofa exclusion. The fifth uses a policy limiting refunds to unopened lamps.

| Hypothesis | Expected | E | C | N | Logits (E, C, N) | Verdict at 0.75 |
| --- | --- | ---: | ---: | ---: | --- | --- |
| Returns accepted within 30 days | E | 0.9910 | 0.0008 | 0.0082 | 3.8133, -3.3286, -0.9753 | Supported |
| Return shipping is free | C | 0.0017 | 0.9924 | 0.0059 | -2.5037, 3.8946, -1.2231 | Contradicted |
| Refunds arrive within 48 hours | N | 0.7667 | 0.0596 | 0.1738 | 1.2349, -1.3200, -0.2494 | **Supported (wrong)** |
| Customized sofa return within 30 days | C | 0.2526 | 0.7223 | 0.0250 | 0.3638, 1.4143, -1.9488 | **Unsupported (wrong)** |
| All lamps qualify for refunds | C | 0.0025 | 0.9912 | 0.0063 | -2.2440, 3.7216, -1.3364 | Contradicted |

Four of five dominant classes were correct; three of five final verdicts matched. The 48-hour refund assertion crossed the entailment threshold without evidence. The sofa claim had the correct dominant class but missed the contradiction threshold.

Wording mattered: changing “within 48 hours” to “in 48 hours” reduced entailment from 0.7667 to 0.2090. The original raw-text probe scored 66.67% instead of the expected 33.33%. The final handwritten mixed example uses the latter wording; its success does not establish robustness to the former.

Context also mattered: the exact Planning Studio prohibition scored 0.9936 entailment alone. An indexed passage containing it scored 0.7633 contradiction in a batch and 0.7914 alone. An unrelated online-purchase passage scored 0.9781 contradiction. These failures motivated sentence selection. In a separate five-premise probe, the largest single-versus-batched probability difference was 0.1470. A long-reference test created five windows and found late supporting text with 0.9852 entailment; an over-budget claim was rejected.

## Aggregation and citation boundaries

| Test input | Observed decision |
| --- | --- |
| E or C = 0.749999, opposite below threshold | Unsupported |
| E = 0.750000 or 0.750001 alone | Supported |
| C = 0.750000 or 0.750001 alone | Contradicted |
| Both reach threshold, or unresolved ambiguity | Needs review |
| No evidence for unambiguous claim | Unsupported |
| No claims | Zero counts; groundedness and fully-grounded null |

Hosted citation validation can recover original excerpts after whitespace normalization, omitted Markdown bold markers or wrapping quotes. Citations must belong to one candidate passage. Invalid hosted verification results become needs-review with candidate IDs; invalid extraction excerpts still fail before verification. Auto mode can fall back locally when Groq routes are exhausted.

## Regression results

The December 14 submission run with `CLAIMLENS_RUN_MODEL_TESTS=1` and optional dependencies installed recorded **27 passed, 1 expected failure, 0 skipped**. All three assessment examples passed. The standalone regression still expects the unopened-product rule to be supported. Only the [documented scope conflict](Detailed-Evaluation-Results#submission-baseline) is marked as an expected failure. Ruff lint, formatting, the uv lockfile and installed dependencies passed their checks. DeepEval and pytest-asyncio emitted warnings.

The earlier component validation recorded 24 passing tests before the raw-reference regression was added.

See [Experiments and Model Selection](Experiments-and-Model-Selection) for paired comparisons and [Detailed Evaluation Results](Detailed-Evaluation-Results) for final denominators. The source was the repository's component validation report and saved-run summaries; raw local logs are not published.
