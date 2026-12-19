# Development checklist — Financial RAG with local CrossEncoder

Status: tested original offline MVP. The detailed checklist below remains the broader release plan; unchecked live-provider and production work is not claimed complete.

Reference: [The Gen Academy / 2B-Financial-Document-Intelligence-Pipeline](https://github.com/The-Gen-Academy/2B-Financial-Document-Intelligence-Pipeline), revision `39d2249c8135d24af99e99d2a6c33488ad2f6dc0`; local source `D:\AI-Portfolio\reference-repos\2B1`. No reuse license was found in audited tracked files. Write original code, fixtures, reports and diagrams; do not copy the notebook or inherited benchmark results.

## 1. Dataset and numerical evidence contracts — offline

- [ ] Begin with original miniature synthetic filings containing two companies, two fiscal years, tables, units and footnotes. No SEC download or model call is needed.
- [ ] Define a dataset manifest with document ID, issuer, form, fiscal period, source URI, accession ID when applicable, file hash, retrieval date and reuse/provenance notes. Pin documents rather than selecting the latest two filings at runtime.
- [ ] Define table/fact records with metric, value, unit/scale, currency, fiscal year, column heading, page/section and exact evidence location.
- [ ] Define stable chunk and citation schemas retaining company/year/table provenance through all retrieval stages.
- [ ] Define embedding/reranker/generator interfaces with deterministic test doubles. Fake rankings must be labeled and never claimed as measured model performance.

## 2. Parser, chunking and local retrieval — offline first

- [ ] Implement original markup/header cleaning with every import/helper defined; verify a fresh run rather than relying on notebook execution history.
- [ ] Preserve rows, column headers, units and footnotes. Do not discard a valid financial table solely because it has a low alphabetic-character ratio.
- [ ] Implement a fixed-size baseline and a semantic-boundary strategy through the same document/chunk contracts. Enforce token-window limits explicitly.
- [ ] Implement content-hash IDs and idempotent ingestion; use dataset-specific namespaces. Namespace-wide deletion must not occur during routine ingestion.
- [ ] Implement candidate retrieval, local pair scoring, stable tie ordering and top-N selection without mutating shared document metadata.
- [ ] Produce an offline CLI answer/report with validated evidence citations and an explicit insufficient-evidence result.

## 3. Independent experiment and error handling

- [ ] Compare A: fixed/no reranking, B: semantic/no reranking, and C: semantic/local CrossEncoder with the same corpus and labeled queries.
- [ ] Control candidate counts and record when experiments use different pools; report both ranking improvement and retrieval misses.
- [ ] Validate company, year, unit and arithmetic-related claims separately from LLM faithfulness scoring.
- [ ] Add timeouts, bounded retries, cancellation and partial-failure reporting around eventual hosted providers. Treat model/cache absence as an explicit setup condition.
- [ ] Record chunking configuration, dataset hash, embedding/reranker revisions, candidate counts, latency and provider usage in each run artifact.

## 4. Dependencies and credentials — later, opt-in

- [ ] Select compatible Python/package versions and create a lockfile for the original package. Candidate packages: Pydantic, pytest, NumPy, sentence-transformers, tokenizer utilities and a chosen local CrossEncoder/FlashRank adapter; LangChain/LangGraph are optional design choices.
- [ ] Download embedding and reranker model files only in a separate approved setup step, with model revisions and license checks. CPU is the baseline; GPU acceleration is optional.
- [ ] If preserving the source's embedding choice, document `BAAI/bge-base-en-v1.5` and its 768-dimensional contract; do not inherit inconsistent BGE-large diagram labels.
- [ ] If using Pinecone, add a compatible SDK and `PINECONE_API_KEY`; verify index dimension/metric and isolate original project data. A local vector-store adapter can support early development without a hosted service.
- [ ] Optional live generation/RAGAS evaluation needs `OPENAI_API_KEY`; install compatible OpenAI/RAGAS/datasets components and explicitly budget calls. The local CrossEncoder itself needs no paid rerank API key.
- [ ] The reference expects `HUGGINGFACEHUB_API_TOKEN` in Colab; decide whether the selected model needs authentication in the original app and document that accurately.
- [ ] Add an optional SEC downloader with a real configured contact identity and pinned accession selection only after offline parsing works. Do not include Colab `userdata`, install cells or shell commands in application startup.

## 5. Meaningful acceptance suite

- [ ] Use at least 10 original labeled financial queries plus adversarial controls for wrong year, wrong company, absent metric, conflicting units and a table split near a header.
- [ ] Assert exact value, scale, currency, fiscal year and evidence location for every numeric case. Correct-looking numbers from the wrong filing must fail.
- [ ] Test deterministic candidate/tie selection, empty candidates, oversized chunks, missing model cache, invalid index dimensions and repeated ingestion.
- [ ] Confirm neither fixture ingestion nor ordinary live ingestion deletes a namespace; check stable IDs and unchanged unrelated documents.
- [ ] Publish per-query exact-figure/citation results, retrieval quality and latency for all three experiments. RAGAS is additional evidence, not a replacement for deterministic numerical tests.

## 6. Release gate

- [ ] Original package runs from a documented clean environment; offline suite passes without keys or network access.
- [ ] Any live results have reproducible pinned inputs, configurations and run artifacts. Academy benchmark values are not presented as this project's performance.
- [ ] Dependency/model/data licenses, attribution, secret scanning, README limitations and failure behavior are reviewed.
- [ ] Remove `NOT_READY_FOR_PUBLICATION` only after implementation and evidence exist. No GitHub push or publication occurs as part of preparation.


## Verified offline delivery

- [x] Original `financial_rag.py` application and synthetic fixtures implemented.
- [x] 12 automated tests pass; 16/16 labeled synthetic cases match.
- [x] README, empty .env.example, .gitignore and offline evidence are present.
- [x] No source copying, package installation or paid/provider call.
- [ ] Live dependencies, real-provider quality and publication gates remain pending.


## Offline publication preparation

The broad integration checklist above remains a development plan. Publishing an honestly labeled offline MVP is a narrower release scope. See [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) for concrete local checks, pending owner sign-off and hosted-CI verification. Real models/providers remain incomplete and are not prerequisites for calling this specific release an offline simulation.
