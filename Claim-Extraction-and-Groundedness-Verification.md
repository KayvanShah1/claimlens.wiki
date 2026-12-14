# Claim Extraction and Groundedness Verification

The checker evaluates assertions in the AI answer, not whether the customer question is factually correct. A valid source excerpt establishes traceability, but not that a rewritten assertion retains all of its original meaning.

## Claim extraction

The hosted extractor uses structured LLM output to separate independently verifiable claims, resolve subjects using the optional question, retain numbers, negation and qualifiers, and mark unresolved ambiguity. Each extracted claim includes a normalized assertion, an original answer excerpt, an ambiguity flag and a claim number. Application validation requires a nonempty contiguous `source_text` substring in the original answer. Invalid excerpts raise an error before verification.

The local baseline uses sentence extraction. It is not equivalent to contextual atomic decomposition; it can merge statements, lose context or retain non-factual text. The complete original answer is retained in the report. See [Component Validation and Diagnostics](Component-Validation-and-Diagnostics) for the development probes and [Detailed Evaluation Results](Detailed-Evaluation-Results) for remaining errors.

## Verification routes

```mermaid
flowchart TB
    A["Extracted claim"] --> B{"Ambiguous?"}
    B -->|Yes| R["Needs review"]
    B -->|No| C["Direct or indexed evidence"]
    C --> D{"Candidates available?"}
    D -->|No| U["Unsupported"]
    D -->|Yes| E{"Hosted route enabled?"}
    E -->|Yes| F["Groq structured verdict and citation"]
    E -->|No| G["Local NLI"]
    F --> H["Validate verdict and source excerpt"]
    F -->|Exhausted request in auto mode| G
    H -->|Invalid output| R
    H -->|Valid output| Z["Claim result"]
    G --> I["Aggregate entailment and contradiction"]
    I --> Z
    R --> Z
    U --> Z
```

The diagram abstracts error propagation. In explicit `groq` mode an exhausted provider request is surfaced instead of falling back. In `auto`, a failed extraction falls back to sentence extraction, which also selects local verification; if provider verification fails during an answer, remaining claims use the local path. An invalid verification output is isolated to that claim, marked `NEEDS_REVIEW`, and candidate IDs are retained.

### Hosted verification

The default primary model is `openai/gpt-oss-120b`. Configured credential/model combinations are tried at most once per call; the client begins from the last successful route. Structured output contains the verdict, reason and evidence. Support and contradiction require an evidence excerpt found within an individual candidate passage. The verifier can recover an exact source span after permitted whitespace or Markdown normalization, but cannot use invented citations or an answer excerpt as policy evidence.

The configured fallback list is in [settings](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/settings.py). A provider route being configured does not imply it was tested or will remain available. HTTP 401 was made retryable after authentication failures interrupted early runs. Hosted mode transmits the answer and reference material to Groq; avoid sending sensitive material without authorization.

### Local verification

The default CPU verifier is `cross-encoder/nli-MiniLM2-L6-H768` using `onnx/model_quint8_avx2.onnx`. The model, tokenizer and label mapping are downloaded on demand through Hugging Face and cached. ONNX Runtime uses the CPU execution provider. The AVX2 artifact has CPU compatibility requirements; not all hardware was tested.

NLI scores a premise (reference evidence) against a hypothesis (claim) and produces entailment, contradiction and neutral probabilities. Labels are resolved from model configuration instead of assuming class order. The [local selector](Hybrid-Retrieval-and-Evidence-Selection) ranks sentences even for a single candidate or a raw reference. Up to two distinct original sentences reach MiniLM. The customer question is never used as reference evidence.

Long passages are windowed with a default 384-token window and 32-token overlap, constrained by the 512-token pair budget after accounting for the claim and special tokens. The code verifies actual pair length, rejects over-budget claims and avoids silently truncating claims. Inference batches are padded to the longest pair in the batch, with attention masks and model-dependent input names.

### Aggregation and evidence

Local aggregation uses the strongest entailment and contradiction scores across evidence. Both default thresholds are 0.75.

| Condition | Verdict |
| --- | --- |
| Entailment reaches threshold, contradiction below | `SUPPORTED` |
| Contradiction reaches threshold, entailment below | `CONTRADICTED` |
| Neither reaches threshold, or no evidence for an unambiguous claim | `UNSUPPORTED` |
| Both reach threshold, unresolved ambiguity or invalid hosted verification output | `NEEDS_REVIEW` |

In the standalone example, the customized-product exclusion triggers a false contradiction against a rule about unopened products. Strong support and strong contradiction together yield `NEEDS_REVIEW`. The [regression test](https://github.com/KayvanShah1/claimlens/blob/main/tests/test_nli_integration.py) retains `SUPPORTED` as the correct label.

Hosted structured verification uses its own semantic judgment. Local probabilities are model outputs, not calibrated guarantees of policy correctness. Evidence selection and verification can both fail.

## Report contract

The structured report retains the question, original answer, extraction mode, per-claim verdicts, reasons, evidence and candidate chunk IDs, verdict counts, groundedness, fully-grounded indicator and stage timings.

Groundedness is the number of supported claims divided by all extracted claims. Unsupported, contradicted and needs-review claims do not contribute to the numerator. When no factual claims are extracted, groundedness and fully-grounded are null. Aggregate groundedness can conceal missing or merged claims, which is why extraction quality is evaluated separately.

**Code:** [claims](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/verification/claims.py) · [checker](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/verification/checker.py) · [NLI](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/verification/nli.py) · [verdicts](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/verification/verdicts.py) · [models](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/verification/models.py).
