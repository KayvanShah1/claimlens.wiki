# Hybrid Retrieval and Evidence Selection

Indexed mode selects evidence within the designated reference document. Direct text mode bypasses the index. The scope is deliberate: evidence from another policy cannot establish that the supplied reference supports the claim.

## Index construction

```mermaid
flowchart TD
    A["Canonical Markdown + manifest"] --> B["MarkdownNodeParser"]
    B --> C["SentenceSplitter + BGE tokenizer"]
    C --> D["Original text + heading-enriched search text"]
    D --> E["FastEmbed BGE-small / CPU ONNX"]
    D --> F[("LanceDB table + FTS")]
    E --> F
```

LlamaIndex parses heading ancestry and splits within sections. The 384-token chunk budget includes heading context; overlap is configured to 32 tokens, with a 512-token model limit. Heading-only sections are skipped. Oversized lists, tables and clauses may still be split, and exact line offsets are not recorded.

The original passage is stored separately from search text, which includes heading ancestry. Verification cites the original text, not generated breadcrumbs. Canonical documents are indexed once; aliases are resolved through the manifest.

| Setting or measurement | Value |
| --- | --- |
| Embedding | `BAAI/bge-small-en-v1.5` via FastEmbed / CPU ONNX |
| Vector | 384-dimensional Float32 |
| Embedding batch / threads | 64 / 8 |
| Search text tokens (min / median / p95 / max / mean) | 18 / 160 / 379 / 384 / 194.7 |
| Chunks per document (median / mean / max) | 1 / 3.84 / 74 |
| Documents fitting one chunk | 189/299 |
| FTS | English stemming and positions; stop words retained |
| Index | `data/indexes/ikea_policy/`, table `policy_chunks` |

## Query execution

```mermaid
flowchart TB
    Q["Claim + document ID"] --> M["Resolve canonical ID and SHA-256"]
    M --> F["Prefilter to document and hash"]
    Q --> E["Query embedding"]
    F --> V["Exhaustive cosine search"]
    E --> V
    F --> K["BM25 lexical search"]
    Q --> K
    V --> R["Reciprocal rank fusion"]
    K --> R
    R --> T["Top-k original passages"]
    T --> G["Hosted verifier"]
    T --> L["Local sentence selection"]
    A["Raw text alternative"] --> L
    L --> N["ONNX NLI"]
```

LanceDB's native hybrid query uses both dense and lexical search and native `RRFReranker`. Reciprocal rank fusion combines rankings rather than assuming cosine and BM25 scores are directly comparable. Default `top_k` is 10. Vector search is exhaustive cosine, not HNSW. A query with an unknown document ID is rejected. Returned evidence retains the requested document's source URL, including alias lookups.

For local NLI, the same selector handles standalone text, one retrieved chunk or several chunks. It splits each line into sentences, skips heading-only and link-only lines, and ranks distinct sentences by Jaccard similarity between sets of stemmed words. Each selected sentence keeps the source chunk ID and URL. Hosted verification receives the original candidates.

MiniLM scores up to two distinct sentences, even when the first is an exact match. The second can reveal a real conflict. It can also describe a different product, as in the [standalone regression](Detailed-Evaluation-Results#submission-baseline). There is no minimum overlap or relative score cutoff for the second sentence.

## Configuration and reproducibility

```dotenv
CHUNKING__SIZE=384
CHUNKING__OVERLAP=32
EMBEDDING__MODEL_NAME=BAAI/bge-small-en-v1.5
EMBEDDING__DIMENSIONS=384
EMBEDDING__MAX_TOKENS=512
EMBEDDING__BATCH_SIZE=64
EMBEDDING__THREADS=8
INDEX__TABLE_NAME=policy_chunks
INDEX__FTS_LANGUAGE=English
INDEX__FTS_WITH_POSITION=true
INDEX__FTS_STEM=true
INDEX__FTS_REMOVE_STOP_WORDS=false
RETRIEVAL__TOP_K=10
RETRIEVAL__DISTANCE_TYPE=cosine
```

The default model cache root is `data/models/`, with FastEmbed, Hugging Face and NLTK resources in separate cache directories. `MODELS_DIR` moves the shared default; `EMBEDDING_CACHE_DIR`, `TOKENIZER_CACHE_DIR` and `NLTK_DIR` override individual paths. `NLTK_DATA`, if already set, takes precedence. A separate tokenizer repository can be configured with `EMBEDDING__TOKENIZER_REPO`.

Rebuild after changes to the corpus, chunking, embedding model or FTS settings. Keep model dimensions, tokenizer and token budget compatible. Index-only mode uses the existing canonical manifest and replaces the local table.

```python
from claimlens.reference.embeddings import embedding_model
from claimlens.retrieval import retrieve
from claimlens.settings import ReferenceSettings

config = ReferenceSettings()
model = embedding_model(config)
evidence = retrieve(config, "Items can be returned within 30 days", "IKEA-US-015", model)
```

Reuse the model across queries; the ID must exist in the local manifest. Tests with synthetic documents and fake embeddings cover scope, canonical deduplication, dimensions and chunk ancestry.

## Measured behavior

The final reviewed evidence appeared at rank one for 17/18 claims and by rank two for 18/18. Two additional probes needed ranks three and five, so reducing the default limit to two is not justified. No retrieved candidate crossed the requested document boundary in the four expanded evaluation runs. These checks do not prove the absence of evidence for unsupported claims.

RRF ranks relevance rather than entailment. Local models misclassified some claims even with the expected excerpt present. See [Experiments and Model Selection](Experiments-and-Model-Selection) for the whole-passage and focused-sentence comparison.

**Code:** [retrieval](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/retrieval.py) · [evidence selection](https://github.com/KayvanShah1/claimlens/blob/main/src/claimlens/verification/evidence.py).
