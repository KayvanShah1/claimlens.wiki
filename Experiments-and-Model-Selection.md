# Experiments and Model Selection

The most important engineering finding was that supplying relevant evidence was necessary but not sufficient for local NLI. The choice of evidence representation substantially changed inference quality and latency. Groq performed best on the reviewed set, while the quantized MiniLM path remained a useful credential-free alternative.

## Changing datasets

| Stage | Cases | Reviewed claims | Purpose |
| --- | ---: | ---: | --- |
| Early handwritten | 5 | 7 | Included customized-sofa context and unopened-lamp condition |
| Final handwritten | 3 | 5 | Required supported, unsupported and mixed cases |
| Initial IKEA | 8 | 9 | Joint prohibited-return locations counted as one claim |
| Revised IKEA | 8 | 10 | Locations separated for retrieval bypass comparison |
| Verifier comparison | 10 | 14 | Added gift cards and assembly; clarified return eligibility |
| Final IKEA | 13 | 23 | Added Afterpay, post-shipment cancellation and mobility aids |

Early Groq extraction + local verification scored 6/7 on the five handwritten cases, macro F1 0.867 and groundedness MAE zero. The customized sofa was mislabeled unsupported rather than contradicted. The initial indexed runs scored 3/9 and 3/10. The final three-case assessment cannot establish that earlier errors were fixed. Compare only matched alternatives within each experiment; different denominators and prompts make cross-stage comparisons imperfect.

## 1. Full reference or hybrid retrieval?

The paired eight-case experiment fixed four reference documents, ten reviewed claims, saved Groq extractions, extraction times, MiniLM and the 0.75 thresholds. No focused sentence selection was used yet.

| Input | Correct | Macro F1 | Supported recall | Citation hits | MAE | Mean checker time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Full Markdown | 1/10 | 0.063 | 0/7 | 6/9 | 0.500 | 1,402 ms |
| Hybrid chunks | 3/10 | 0.292 | 0/7 | 6/9 | 0.500 | 1,315 ms |

Eight predictions changed; retrieval corrected the invented loyalty-points and countertop assertions but missed all seven supported claims. Exact extraction F1 was fixed at 0.700. An unrelated passage could still produce a stronger contradiction score than the supporting passage. **Decision:** retain scoped retrieval and improve the verifier's evidence input.

## 2. How much evidence should local NLI see?

A = MiniLM INT8 (`cross-encoder/nli-MiniLM2-L6-H768`); B = DeBERTa FP32 (`cross-encoder/nli-deberta-v3-base`). The main comparison uses 14 reviewed claims, plus eight separate probes. Times are means per reviewed claim on the main set, excluding extraction.

| Evidence representation | A main | B main | A extra | B extra | A mean | B mean |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Whole retrieved chunks with headings | 4/14 | 7/14 | 2/8 | 5/8 | 336.7 ms | 2,253.8 ms |
| One selected sentence | 12/14 | 12/14 | 3/8 | 3/8 | 11.5 ms | 41.6 ms |
| Two selected sentences from original text | 12/14 | 11/14 | 5/8 | 4/8 | 33.5 ms | 41.9 ms |
| Manually supplied excerpt | 10/12 | 11/12 | 3/7 | 3/7 | 7.6 ms | 43.4 ms |

The manual-excerpt row excludes unsupported claims without gold evidence. MiniLM missed both gift-card statements despite receiving the expected excerpt; DeBERTa still missed expiry. Switching from heading-enriched search text to original text retained MiniLM's 12/14 reviewed accuracy and lowered end-to-end MAE from 0.250 to 0.150. The countertop verdict moved from false support to unsupported, still not the expected contradiction.

The submission applies the same fixed top-two sentence selection to any nonempty candidate list, including a raw reference. One additional sentence improved the extra probes for both models, although DeBERTa lost one correct main-set prediction. Single-run timings depend on context length and initialization.

## 3. Groq on retrieved passages or full policies?

Both routes used GPT-OSS-120B on the same 14 reviewed claims. Token counts cover verifier calls only.

| Route | Correct / attempted | Citation hits | Mean per claim | p95 | Input tokens | Output tokens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Retrieved passages | 14/14 | 12/12 | 1,005 ms | 1,206 ms | 34,923 | 3,565 |
| Full Markdown | 13/14 | 11/12 | 1,018 ms | 1,333 ms | 38,102 | 3,195 |

The full refund FAQ exceeded the provider request limit (HTTP 413). All 13 completed full-document judgments were correct; the failed request remains in the denominator, and missing usage makes cost comparison incomplete. Earlier GPT-OSS-20B full-text attempts also failed on this case. Other incomplete runs encountered authentication errors and non-verbatim citations. **Decision:** use scoped passages for indexed policies and retain direct text for the standalone use case. This experiment does not prove that full documents produce worse semantic judgments when requests complete.

## 4. How many retrieval candidates?

Eight additional development probes, some of whose topics later entered the expanded dataset, tested the same corpus. They are excluded from the final 23-claim denominator. S = supported, C = contradicted, U = unsupported.

| Probe | Doc | Expected excerpt rank | Expected | MiniLM | DeBERTa | Groq |
| --- | --- | ---: | --- | --- | --- | --- |
| Shipping fees refunded after shipment | 135 | 1 | C | C | C | C |
| Delivery to PO boxes | 135 | 3 | C | C | U | C |
| No replacement of stolen gift-card balance | 174 | 1 | S | U | U | S |
| One mattress exchange within 90 days | 009 | 1 | S | S | S | S |
| Direct Taskrabbit booking requires prepayment | 108 | 5 | C | U | S | C |
| Digital gift-card purchase refundable | 174 | 1 | C | C | C | C |
| $25 voucher for missed assembly appointment | 108 | — | U | U | U | U |
| Gift-card balance check by phone | 174 | 1 | S | U | U | S |
| **Correct** | | | | **5/8** | **4/8** | **8/8** |

The lower-ranked evidence motivates retaining top ten despite rank-two coverage of all 18 expected excerpts in the final set. A separate full-text run scored 8/8 but changed models (GPT-OSS-20B and Qwen), so it is not a matched evidence-only comparison. **Decision:** do not add another reranker or reduce top-k based solely on the small final set.

## 5. Judge sensitivity

With a local checker, Groq can label reviewed claims as a separate diagnostic. With hosted Groq verification, `--judge` measures extraction through G-Eval rather than asking the same verifier to validate itself.

| Saved run | Reviewed accuracy | Exact extraction F1 | Original G-Eval | Replay G-Eval |
| --- | ---: | ---: | ---: | ---: |
| Three handwritten, Groq | 5/5 | 1.000 | 1.000 | 1.000 |
| Ten IKEA, Groq | 14/14 | 0.815 | 0.840 | 0.910 |
| Ten IKEA, local | 12/14 | 0.815 | 0.920 | 0.920 |

The replay rescored saved extractions. The countertop score changed from 0.2 to 1.0; two local scores moved in opposite directions. Judge instructions were refined, so these differences cannot be attributed solely to sampling. In the local run the separate Groq verdict judge achieved macro F1 1.000 against reviewed labels and Cohen's kappa 0.767 against MiniLM. These are diagnostics rather than substitutes for reviewed labels.

## Final selection

The submission retains Groq when configured and MiniLM INT8 for offline use. Local verification ranks distinct sentences by stemmed Jaccard similarity and keeps up to two, without a relative score or shared-term cutoff. Both NLI thresholds remain 0.75. This leaves room for conflicting evidence, even when the first match is exact.

The [submission baseline](Detailed-Evaluation-Results#submission-baseline) includes the four standalone claims alongside the earlier sets. The [evaluation report](https://github.com/KayvanShah1/claimlens/blob/main/docs/EVALUATION.md) distinguishes the current results from the historical comparisons above.
