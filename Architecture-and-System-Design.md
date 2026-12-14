# Architecture and System Design

ClaimLens separates reference preparation, extraction, evidence retrieval, verification and evaluation. A small standalone checker satisfies the assessment, while an embedded index supports longer real-world policy documents. The reference is mandatory: either text or an indexed document ID must be supplied (the built-in examples supply their own references).

## System boundaries

```mermaid
flowchart TB
    subgraph PRE["Reference preparation"]
        P["Policy sources"] --> M["Canonical Markdown + manifest"]
        M --> C["Section-aware chunks and embeddings"]
        C --> DB[("LanceDB hybrid index")]
    end
    subgraph RUN["Runtime checker"]
        A["AI answer + optional question"] --> X["Claim extraction"]
        R{"Required reference · choose one"}
        R -->|Raw text| D["Direct evidence"]
        R -->|Document ID| H["Document-scoped hybrid retrieval"]
        X --> H
        X --> V["Claim verification"]
        D --> V
        H --> V
        V --> Z["Verdicts, evidence and groundedness"]
    end
    DB --> H
    subgraph EV["Evaluation workflow"]
        GT["Reviewed claims, labels and excerpts"] --> E["Metrics and optional judge"]
    end
    Z -.-> E
```

The two reference routes are alternatives, not simultaneous inputs. The evaluation workflow can run with hosted or local inference. It does not control the runtime checker.

## Runtime interfaces

| Entry point | Reference handling |
| --- | --- |
| `Checker.check(reference, answer, question=...)` | Wraps nonempty text as one evidence item; no index required |
| `Checker.check_document(document_id, answer, question=...)` | Resolves the document and retrieves candidate passages per claim |
| `check_groundedness(...)` | Convenience function for direct text verification |
| `claimlens --examples` | Runs the handwritten standalone examples |

The CLI makes `--reference`, `--document-id` and `--examples` mutually exclusive. A customer question is optional context, never evidence. Corpus-wide verification without a reference ID is not implemented.

```mermaid
sequenceDiagram
    participant U as Caller
    participant C as Checker
    participant X as Extractor
    participant E as Evidence source
    participant V as Verifier
    U->>C: answer, question, reference text or ID
    C->>X: answer and question
    X-->>C: claims and answer excerpts
    loop Each claim
        C->>E: claim text (unless ambiguous)
        E-->>C: direct reference or retrieved passages
        C->>V: claim and candidates
        V-->>C: verdict, reason and evidence
    end
    C-->>U: structured groundedness result
```

## Module responsibilities

| Package or module | Responsibility |
| --- | --- |
| `dataset/` | Acquisition, canonical conversion and index construction |
| `claimlens.reference` | Reference models, manifest loading, chunking and embeddings |
| `claimlens.retrieval` | Document-scoped hybrid retrieval |
| `claimlens.verification` | Extraction, evidence providers, local NLI, hosted verification, aggregation and output models |
| `claimlens.llm` | Structured provider calls, credential/model routing and usage accounting |
| `claimlens.settings` / `cl_utils` | Typed configuration, workspace paths, logging and shared timings |
| `evals/` | Reviewed datasets, component and end-to-end passes, metrics and optional judge |

## Design choices

- Direct text is the minimal path; no crawling, embedding service or database is necessary for the core brief.
- Indexed mode uses LanceDB with exhaustive cosine and BM25 fused by RRF. The small corpus does not warrant an approximate vector index or additional reranker on current evidence.
- Hosted verification uses structured Groq responses. The local path uses sentence extraction and MiniLM INT8 ONNX. Auto mode can fall back when provider requests are exhausted.
- Search ranking, semantic entailment and evidence validation are separate concerns. Search similarity is not a verdict.
- Reviewed-claim evaluation isolates verification from decomposition, allowing extraction failures to remain visible.

See [Claim Extraction and Groundedness Verification](Claim-Extraction-and-Groundedness-Verification) and [Experiments and Model Selection](Experiments-and-Model-Selection) for the implementation details and measured rationale.

**Code:** [checker](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/verification/checker.py) · [CLI](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/cli.py) · [retrieval](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/retrieval.py) · [evaluator](https://github.com/KayvanShah1/claimlens/blob/main/evals/src/evals/evaluator.py).
