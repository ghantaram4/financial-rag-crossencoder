# Financial RAG Pipeline with Cross-Encoder Reranking
**AI Engineering Portfolio | Advanced RAG Pipeline**

A financial document retrieval pipeline that extracts exact figures from SEC-style filings. Implements **table-aware chunking** to preserve financial table structure, plus a **cross-encoder reranking** step that re-scores candidates by seeing the full (query, chunk) pair jointly — fixing the precision failures that plague bi-encoder-only retrieval on financial data.

---

## Architecture

```
Financial Query
      │
      ▼
  [Query Parser]          ← extract: issuer, metric, fiscal year
      │
      ▼
  [Corpus Loader]         ← CSV-based financial filings
      │                      structured: doc_id, issuer, metric, value, scale
      │
      ▼
  [Table-Aware Chunker]   ← preserves table row boundaries
      │                      sliding window over structured rows
      │
      ▼
  [BM25 Retriever]        ← initial candidate retrieval (top-k)
      │
      ▼
  [Cross-Encoder          ← re-scores (query, chunk) pairs jointly
   Reranker]                 filters irrelevant chunks that share vocabulary
      │
      ▼
  [Exact Figure           ← extracts precise numerical values
   Extractor]                with scale (millions/billions) and currency
      │
      ▼
   Answer: "$391,035M USD" + source citation
```

---

## Why Cross-Encoder Reranking?

| Problem | Bi-Encoder Only | + Cross-Encoder |
|---|---|---|
| "Revenue but wrong year" | Retrieved (shares vocabulary) | Filtered (sees full context) |
| "Similar metric, wrong company" | Retrieved | Filtered |
| Table rows without headers | Meaningless numbers | Skipped — no context |

The bi-encoder scores query and chunk **independently**. The cross-encoder sees the **(query, chunk) pair jointly** — it can distinguish "this chunk mentions revenue but for FY2023" from "this chunk has FY2024 revenue."

---

## Tech Stack

| Component | Implementation | Purpose |
|---|---|---|
| Data Format | Structured CSV | Financial filings with metadata fields |
| Chunking | Table-aware windowing | Preserve row boundaries in financial tables |
| Initial Retrieval | BM25 | Keyword-based candidate generation |
| Reranking | Cross-encoder scorer | Joint (query, chunk) relevance scoring |
| Figure Extraction | Rule-based parser | Exact values with scale and currency |
| Evaluation | Fixture harness | Expected-figure matching |

---

## Project Structure

```
financial-rag-crossencoder/
│
├── financial_rag.py            ← Pipeline: chunking, retrieval, reranking, extraction
│
├── data/
│   ├── filings.csv             ← Financial filing records (issuer, metric, value, scale)
│   └── evaluation.json         ← Evaluation cases with expected figures
│
├── tests/                       ← Unit tests and release safety
├── tools/                       ← Release scanning and offline checks
├── validation/                  ← Results and logs
├── .github/workflows/           ← CI pipeline
├── requirements.txt
├── LICENSE                      ← MIT
└── README.md
```

---

## Setup & Usage

```bash
# Ask a financial question
python -B financial_rag.py ask "What was Apple's revenue in FY2024?"

# Run evaluation
python -B financial_rag.py evaluate

# Run all tests
python -B -m unittest discover -s tests -v
```

---

## Key Design Decisions

**Table-aware chunking over fixed-size splitting**
Fixed 512-character windows cut financial tables mid-row — you get `$391,035` without knowing it means total net sales. Table-aware chunking keeps rows with their headers.

**Two-stage retrieval**
BM25 retrieves fast but noisy (anything mentioning "revenue" scores high). The cross-encoder reranker is slower but sees full context — it filters "revenue, wrong year" chunks that BM25 can't distinguish.
