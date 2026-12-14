# Limitations and Production Roadmap

ClaimLens is a technical assessment prototype. It verifies an answer relative to a designated reference, not whether the reference is true, complete, authorized or current. Its recorded results do not support autonomous production use.

## Known boundaries

| Area | Current limitation | Consequence |
| --- | --- | --- |
| Claim extraction | Can merge atomic restrictions or drop conditions | A correct verdict can apply to the wrong assertion; aggregate scores can hide errors |
| Local extraction | Sentence-based baseline lacks robust contextual decomposition | Merged statements, unresolved references and omitted qualifiers |
| Retrieval | Restricted to one supplied document and its hash | No corpus-wide or multi-document reasoning |
| Evidence selection | Up to two distinct sentences for any raw or indexed reference | A second sentence may apply to a different product, or a qualifier may be lost |
| Local NLI | Wording-sensitive, uncalibrated probabilities | False support, missed contradiction and ambiguous results |
| Hosted verification | Provider limits, variability and citation errors | Request failures, cost, latency and need for output validation |
| Coverage | 300 acquired pages with linked PDF text excluded | Incomplete policy coverage; HTTP success is not content integrity |
| Groundedness | Supported-claim fraction, not completeness | Missing required facts are not detected; a zero-claim answer receives null |
| Evaluation | Small, development-informed single-domain dataset; no reviewed needs-review cases | No independent generalization or calibration guarantee |
| Hardware | Default local artifact is AVX2 optimized | Other CPU architectures require compatibility checks |

In the [submission baseline](Detailed-Evaluation-Results#submission-baseline), an exclusion for customized items caused an incorrect review flag on an unopened-item rule. The 23/23 hosted IKEA reviewed verdicts also concealed loss of the cancellation condition in two extracted claims.

## Prioritized future work (not implemented)

### 1. Improve decomposition before increasing model complexity

Hold the reviewed claims and retrieved evidence fixed. Repeat extraction on the current cases, then evaluate unseen examples containing independent restrictions, conditional clauses, pronouns, numeric ranges, exceptions and ambiguous subjects. Check each condition explicitly instead of relying on groundedness MAE or exact text alone. Measure stability across repeated hosted calls and preserve real failure examples as regression fixtures.

### 2. Evaluate completeness and calibration

The optional assessment stretch of detecting missing required facts is not implemented. Introduce reviewed required-answer facts separately from the answer's extracted claims; a missing required fact is not the same as an unsupported assertion. Add off-topic, ambiguous, conflicting and no-factual-claim cases. Evaluate false-support risk and review thresholds on a held-out sample rather than tuning thresholds on the current examples. Keep a human review route for ambiguous or high-impact verdicts.

### 3. Support applicable multi-document policies as a distinct mode

The current document-scoped checker aligns with the brief. Corpus-wide retrieval could be valuable for a customer-support answer whose claims span returns, delivery, payments or warranty policies. This would change the question from document groundedness to knowledge-base groundedness and must remain opt-in. Design applicability filters for region, policy version and product or service scope; retain per-claim document provenance and handle conflicting versions explicitly. Do not silently search other documents when the designated reference lacks support.

### 4. Operationalize reference and inference governance

Version the corpus and policy applicability metadata, preserve reproducible snapshot identities and monitor changes. Add authorization-aware retrieval, retention rules, sensitive-data filtering and explicit hosted-provider consent for appropriate workloads. Review reference ingestion permissions; do not redistribute protected content by default. Treat reference text and generated answers as untrusted inputs, and test prompt-injection and adversarial citation cases. These safeguards require separate implementation and evaluation.

### 5. Measure production behavior

Track latency distributions, provider usage, fallback rate, verdict distributions, retrieval misses and review outcomes. Separate cold starts, warm inference, retrieval, extraction, verification and judge costs. Add concurrent workload and failure-recovery tests across supported platforms. Choose retrieval or model improvements from measured bottlenecks rather than increasing architecture complexity preemptively.

## Non-goals for the assessment

No new hosted database, corpus-wide search, additional reranker or more complex agent architecture is necessary to meet the original brief. The standalone checker, three handwritten cases and tests are the core deliverables. The indexed corpus and evaluation experiments provide additional engineering evidence; the roadmap is not a claim that production features exist today.
