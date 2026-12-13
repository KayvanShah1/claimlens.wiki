# ClaimLens

**Grounded in Evidence.**

ClaimLens is a claim-level groundedness checker for AI-generated customer-support answers. It determines whether individual assertions are supported, contradicted or unsupported by a designated reference, and flags ambiguous or invalid verification results for review. The system was built for the [Grounded or not assessment](https://github.com/KayvanShah1/claimlens/blob/main/docs/brief.md).

A standalone text reference is sufficient to run the checker. An indexed collection of IKEA US customer-service pages extends the exercise to realistic policies, without changing the document-grounded verification objective.

## Technical documentation

| Page | Scope |
| --- | --- |
| [Architecture and System Design](Architecture-and-System-Design) | Runtime paths, module boundaries and design rationale |
| [Reference Data Preparation](Reference-Data-Preparation) | Discovery, rendering, conversion, provenance and index integrity |
| [Hybrid Retrieval and Evidence Selection](Hybrid-Retrieval-and-Evidence-Selection) | Chunking, embeddings, hybrid search and evidence selection |
| [Claim Extraction and Groundedness Verification](Claim-Extraction-and-Groundedness-Verification) | Context resolution, hosted and local verification, citations and aggregation |
| [Component Validation and Diagnostics](Component-Validation-and-Diagnostics) | Component probes, provider behavior, thresholds and regression results |
| [Experiments and Model Selection](Experiments-and-Model-Selection) | Controlled comparisons and the decisions they informed |
| [Detailed Evaluation Results](Detailed-Evaluation-Results) | Reviewed labels, end-to-end results, per-case outcomes and usage |
| [Limitations and Production Roadmap](Limitations-and-Production-Roadmap) | Known failures, scope boundaries and future work |

## Reading the results

The recorded Groq run classified 23/23 reviewed IKEA claims correctly. That is not end-to-end accuracy: extraction merged two restrictions and lost a condition in another answer. The local MiniLM INT8 path classified 19/23 reviewed claims correctly; DeBERTa FP32 classified 18/23.

All measurements here describe saved December 2026 experiments on the development corpus, not a new evaluation or an independent production benchmark. The [repository](https://github.com/KayvanShah1/claimlens) contains installation instructions, the original assessment brief and submission-facing reports. Raw policy snapshots and diagnostic logs are not included in this Wiki.
