# DocuLens
### Evidence-First Technical Document Intelligence

**An engineering prototype for extracting, retrieving, and answering questions from technical PDF documents with traceable source evidence.**

[GitHub Repository](https://github.com/anuushka-dev/Doculens) · [Phase 0: Feasibility](Phase-0-Feasibility) · [Architecture and Trade-offs](Architecture-and-Trade-offs)

---

## Project Overview

Technical documents contain requirements, specifications, procedures, and structured information that can be difficult to locate manually. DocuLens explores how to make that information easier to query while keeping answers tied to the original document.

The intended workflow is:

1. Upload a technical PDF.
2. Extract text page by page and preserve page numbers.
3. Retrieve passages relevant to a question.
4. Generate an answer supported by source evidence, or abstain when evidence is insufficient.
5. Provide page-level citations and optionally return schema-validated JSON.

**Release 1 scope:** One English, text-selectable PDF per session.

DocuLens is an actively developed prototype. Retrieval, grounded question answering, structured extraction, and the user interface are not yet complete as integrated application features.

## Engineering Work Completed

### PDF Ingestion API

- Built a FastAPI application with `GET /health` and `POST /documents/extract`.
- Implemented PDF text extraction using PyMuPDF.
- Added validation for malformed, encrypted, empty, and unsupported documents.
- Enforced a 20 MiB upload limit and a 250-page limit.
- Preserved one-based page numbering in extraction results.
- Added generated document identifiers and SHA-256 document digests.
- Used typed Pydantic schemas for structured responses.
- Added automated tests, Ruff linting, Docker configuration, and CI image-build verification.

### Local Model Feasibility

Evaluated local inference using Ollama and `qwen3.5:2b`, without paid model API calls.

The experiments measured request completion, latency, answerability, abstention, and mechanical citation checks separately. The results also identified a temporal-grounding failure that remains unresolved.

### Embedding Feasibility

Ran a local smoke test with `nomic-embed-text` to check embedding availability, vector dimensions, repeatability, and a simple similarity-ranking example.

The results support a provisional direction for retrieval development, not a claim that the complete retrieval pipeline works.

## Technology Stack

| Area | Technology | Status |
|---|---|---|
| Language | Python 3.12 | Development environment |
| API | FastAPI | Implemented |
| PDF extraction | PyMuPDF | Implemented and evaluated |
| Data validation | Pydantic | Implemented for extraction responses |
| Testing | pytest, HTTPX | Automated test suite |
| Linting | Ruff | Used in CI |
| Containers | Docker, Docker Compose | Local container and CI build verified |
| Local model runtime | Ollama | Feasibility experiments completed |
| QA model candidate | `qwen3.5:2b` | Candidate only; grounded-answer reliability unproven |
| Embeddings candidate | `nomic-embed-text` | Basic local smoke test passed |
| Vector index | In-memory FAISS | Provisional choice; application integration not yet validated |
| Planned interface | Streamlit | Not implemented |
| Planned retrieval | Page-aware chunking and top-k search | Not implemented as an integrated pipeline |

## Measured Results

### PDF Extraction

| Measurement | Result |
|---|---:|
| PDFs audited | 7 |
| PDFs included in cross-parser comparison | 5 |
| Eligible pages compared | 381 |
| Weighted normalized-token agreement between PyMuPDF and Poppler | 99.94% |
| Eligible pages below 95% agreement | 0 |
| PDF page counts matching across parsers | 7/7 |

**Interpretation:** These results show strong agreement between two parsers on the sampled text-bearing PDFs. They do not establish ground-truth extraction recall. Two image-bearing course-note PDFs had no usable text layer detected by the tested parsers.

### Local Model Benchmark

| Measurement | Result |
|---|---:|
| NIST excerpt-summary requests completed | 21/21 |
| Request errors | 0 |
| Median latency | 2.125 s |
| Nearest-rank P95 latency | 2.873 s |
| Maximum latency | 3.770 s |
| Paid model API spend | ₹0 |
| First-pass answers broadly supported | 16/21 |
| Partial answers | 3/21 |
| Weak or misaligned answers | 2/21 |

The qualitative answer review was preliminary, not a formal factual-accuracy score.

### Embedding Smoke Test

| Measurement | Result |
|---|---:|
| Embedding requests | 5 |
| Vector dimensions | 768 |
| Same-input cosine similarity | 1.000000 |
| Similarity to toy relevant document | 0.835738 |
| Similarity to unrelated document | 0.443205 |
| Toy relevance ordering | Passed |
| Median latency | 0.075 s |
| Maximum latency | 50.18 s |
| Additional slow request | 11.09 s |
| Paid API spend | ₹0 |

The smoke test did not validate FAISS operations or retrieval effectiveness on a labelled question set.

### Grounded-QA Risk Evaluation

The pilot used 21 labelled questions against one three-page DevOps job-profile PDF: 13 answerable and 8 unanswerable.

| Measurement | Targeted prompt v3 |
|---|---:|
| Requests completed | 21/21 |
| Expected status matched | 20/21 (95.24%) |
| Answerable questions marked answered | 13/13 |
| Correct abstentions | 7/8 (87.5%) |
| Mechanical citation checks passed | 16/21 (76.19%) |
| Median latency | 5.593 s |

An offline, typography-aware citation recheck passed 17/21 cases mechanically without additional model calls. One unsupported-answer failure remains: the model inferred that a vacancy was currently open from a historical invitation.

**These status and citation figures are not factual-accuracy scores.** Grounded-answer reliability remains unproven.

## Current Status

### Implemented and verified

- FastAPI health and PDF extraction endpoints.
- Page-wise PDF extraction and input validation.
- Typed extraction responses and document identifiers.
- Automated tests and linting.
- Local Docker image build and API smoke test.
- GitHub Actions CI run with passing lint, tests, and Docker image build.

[View the successful CI run](https://github.com/anuushka-dev/Doculens/actions/runs/38841313980)

### In progress or planned

- Page-aware chunking.
- Integrated local embeddings and vector indexing.
- Evidence retrieval and retrieval-quality evaluation.
- Grounded question answering with citation validation and safe abstention.
- Schema-validated JSON extraction.
- Streamlit demo interface.
- End-to-end reliability and prompt-injection tests.

## Architecture Direction

The provisional target pipeline is:

`PDF Upload → Validation → PyMuPDF Extraction → Page-Aware Chunks → Local Embeddings → In-Memory FAISS → Evidence Retrieval → Grounded Answer or Abstention`

Structured JSON validation and the user interface will be added as separate components.

This is a target architecture, not a description of a fully integrated system. The embedding/index path remains provisional until actual retrieval operations and retrieval quality are tested.

## Next Engineering Milestones

| Phase | Objective | Acceptance target |
|---|---|---|
| Phase 0 | Feasibility | Closed with qualified outcome |
| Phase 1 | Ingestion and parsing | Preserve page IDs and validate document handling |
| Phase 2 | Retrieval | Evaluate 30 labelled queries; target Recall@5 ≥ 0.80 |
| Phase 3 | Grounded Q&A and JSON | Evaluate answerable and unanswerable cases, citation support, abstention, and schema validity |
| Phase 4 | Reliability and guardrails | Test failures, restart behavior, logging safety, and prompt injection |
| Phase 5 | Demo and handoff | Reproducible setup, minimal UI, documentation, and delivery verification |

The stated retrieval target is a future acceptance criterion, not an achieved result.

## Documentation

- [Phase 0: Feasibility](Phase-0-Feasibility)
- [Decision](Phase-0-Decision)
- [Why This Decision](Why-This-Decision)
- [Conclusion](Phase-0-Conclusion)
- [Evidence](Phase-0-Evidence)
- [Architecture and Trade-offs](Architecture-and-Trade-offs)

## Engineering Principles

- Ground answers in source evidence rather than model confidence alone.
- Preserve page metadata so citations can be checked against the source.
- Abstain when the evidence does not answer the question.
- Separate retrieval metrics, citation mechanics, and factual correctness.
- Keep provisional design choices distinct from implemented functionality.
- Do not claim production readiness before reliability and quality gates pass.

---

**Project status:** Feasibility completed with documented limitations. The next step is to implement and measure retrieval, then evaluate grounded answer quality independently.
