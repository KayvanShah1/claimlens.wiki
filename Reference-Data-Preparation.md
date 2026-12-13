# Reference Data Preparation

IKEA US English customer-service pages provide policy statements with eligibility conditions, exceptions, deadlines, charges and FAQs. Acquisition preserves source material rather than using an LLM to rewrite policy text.

## Acquisition and conversion

```mermaid
flowchart TD
    S["Existing manifest or Firecrawl Map"] --> U["Normalize and filter URLs"]
    U --> B["Bounded BFS frontier"]
    B --> C{"Valid cached snapshot?"}
    C -->|Yes| R["Rendered HTML + metadata"]
    C -->|No| P["Concurrent Playwright rendering"]
    P --> R
    R --> L["In-scope main-content links"]
    L -->|New URLs within budget| B
    R -->|Traversal complete| X["BeautifulSoup + Markdownify"]
    Z["Existing HTML archive"] --> X
    X --> H["SHA-256 content deduplication"]
    H --> D["Canonical Markdown + documents.json"]
    D --> I["Chunk, embed and build index"]
```

Firecrawl Map seeds discovery from the customer-service root and queries targeting FAQs, knowledge articles, returns, claims, services and terms. URLs must use HTTPS, match `www.ikea.com` and remain under `/us/en/customer-service/`. Query strings, fragments and non-HTML extensions are removed or excluded. BFS follows main-content links, not the entire site. Existing IDs are retained, new IDs are sequential, and each frontier is saved in `sources.json` before acquisition. Depth and source limits bound traversal; existing manifest entries are retained.

Playwright workers share a browser context and use per-worker delays. They wait for substantive content, configured render time and disappearance of visible loading skeletons, expand FAQ controls, and retain rendered body HTML without scripts and stylesheets. Existing snapshots undergo the same content checks before reuse. An acquisition error stops the run; completed snapshots and the saved manifest allow resumption. TaskGroup joins or cancels workers before the browser context closes.

BeautifulSoup removes navigation, footer and other boilerplate. Markdownify retains headings, answers, lists, tables and hyperlinks, resolving relative URLs. Empty or heading-only snapshots are rejected. Exact duplicates share a canonical Markdown file but keep distinct source entries; similar nonidentical documents are retained.

## Provenance and integrity

| Artifact | Contents |
| --- | --- |
| `sources.json` | Stable source IDs and requested URLs |
| `raw/<id>.html` | Rendered HTML body |
| `raw/<id>.json` | Original source fields, final URL, HTTP status, retrieval timestamp and raw HTML hash |
| `documents.json` | Source-to-canonical mapping, relative Markdown path and SHA-256 |
| `markdown/<id>.md` | Canonical reference text |
| LanceDB table | Original passage, heading-enriched search text, vector, chunk ID and document provenance |

Recorded 12–13 December 2026 integrity checks:

| Check | Result |
| --- | --- |
| Discovery | 1 root + 163 map results; 136 additional links at depth one |
| Rendered sources | 300 distinct manifest URLs, 300 HTML and metadata pairs; all HTTP 200 |
| Redirects | 4 final URLs differed from requested URLs |
| Raw hashes | 300/300 matched metadata |
| Canonical files | 299; all 300 sources mapped to a matching Markdown hash |
| Exact duplicate | IKEA-US-245 resolves to IKEA-US-244 |
| Indexed chunks | 1,147 unique IDs, covering all 299 documents |
| Vectors / FTS | 1,147 finite 384-dimensional Float32 vectors; zero unindexed FTS rows |
| Snapshot preservation | All 942 inventoried dataset/index files matched pre-validation hashes |

Every stored original passage occurred in the corresponding Markdown. Cache validation identified several rendered pages without substantive policy content; targeted reacquisition restored the missing content in the exercised examples. HTTP 200 alone did not establish completeness.

## Pipeline performance

Times are seconds. Initial stages were measured across separate operations; only cached runs have end-to-end durations.

| Stage | Initial | Cached run 1 | Cached run 2 |
| --- | ---: | ---: | ---: |
| Firecrawl discovery | 93.72 | Skipped | Skipped |
| Crawl / cache validation | 286.47 | 7.14 | 4.19 |
| Markdown conversion | 6.83 | 4.51 | 4.31 |
| Chunking | 4.73 | 3.96 | 4.51 |
| Embedding and index write | 81.26 | 64.40 | 74.11 |
| Indexing total | 86.20 | 68.46 | 78.87 |
| Full pipeline | Unmeasured | 80.12 | 87.37 |

The first index build included model download. Cached runs reused all 300 HTML snapshots and model resources but rebuilt the index. Indexing took about 85% and 90% of the two cached runs. Stage timestamps and operation totals use different timing boundaries; do not add the initial measurements into a claimed end-to-end duration.

## Configuration and operation

The dataset package owns pipeline orchestration, discovery, rendering, conversion and index writes. `DatasetConfig` inherits reference and shared settings. From the repository root, with a valid Firecrawl key configured:

```bash
uv sync --all-packages
uv run --package dataset playwright install chromium
uv run --package dataset ikea-pipeline
uv run --package dataset ikea-pipeline --index-only
```

Archive conversion is also supported; see the [dataset package README](https://github.com/KayvanShah1/claimlens/blob/main/dataset/README.md) for archive placement and commands. Existing valid snapshots and source IDs are reused. `--refresh-map` repeats discovery. The first indexing run may download model and tokenizer resources.

| Setting | Default / behavior |
| --- | --- |
| `MAP_LIMIT` | 300 per map query |
| `MAX_DEPTH` / `MAX_SOURCES` | 3 / 300 |
| `HEADLESS` | true |
| `MAX_CONCURRENCY` | Available CPU count, with fallback |
| `REQUEST_DELAY` / `RENDER_WAIT_SECONDS` | 1.5 / 3 seconds |
| `TIMEOUT_MS` | 60000 |

Lower concurrency if browser resources or request volume are excessive. On Windows, install full Chromium for non-headless execution. `PYTHONIOENCODING=utf-8` can address terminal encoding issues.

Source code is organized under `dataset/`: `pipeline.py` orchestrates acquisition and indexing, `acquisition/` contains crawler, downloader, cleanup and conversion modules, and `indexing/` loads canonical references and constructs the persistent index.

## Limits

The cap is not proof of exhaustive coverage. URL scope includes informational pages; dynamic content can be incomplete. Linked warranty PDFs are retained as links, not ingested text. Rebuilding from a partial raw set can produce an incomplete manifest; unrelated old Markdown may remain. Hashes establish snapshot identity, not current policy validity. The original 150-source archive was a seed, not the final corpus.

Acquire only authorized content. Do not publish raw snapshots merely because acquisition was permitted. The reported metrics came from saved acquisition logs, manifests and index integrity checks; those raw artifacts are not shipped with the Wiki.

Next: [Hybrid Retrieval and Evidence Selection](Hybrid-Retrieval-and-Evidence-Selection).
