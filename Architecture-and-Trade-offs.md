# Architecture and Trade-offs

## Scoped target flow

1. Accept one English, text-selectable PDF for a session.
2. Extract page-level text with PyMuPDF through the existing FastAPI ingestion path.
3. Split extracted content into retrieval units while preserving page identifiers and source metadata.
4. Embed units locally with Ollama `nomic-embed-text` and index them in an in-memory FAISS index.
5. Retrieve candidate evidence; have the local QA candidate produce an answer or explicit insufficient-evidence response with source-page citations.
6. Validate citation mechanics and structured JSON separately; do not treat either mechanical check as proof of semantic support.

**Implementation boundary:** FastAPI health and document-extraction routes exist. The end-to-end chunking, embedding/index integration, retrieval route, grounded answer route, deterministic evidence verifier, JSON output endpoint, and UI are not yet confirmed as integrated application features. This page describes the target direction, not implemented functionality.

## Trade-offs

| Choice | Benefit | Cost or limitation |
| --- | --- | --- |
| Local Ollama models | No paid model API calls in the recorded experiments; keeps the prototype local | Depends on local CPU/GPU/RAM and can have latency outliers; embedding smoke reached 50.18 s on one call and 11.09 s on another |
| `nomic-embed-text` | Basic embedding endpoint, dimensions, repeatability, and toy ordering were demonstrated | Toy ordering is not Recall@5; real retrieval has not passed F2 |
| In-memory FAISS | Simple index shape for one PDF per session; avoids an extra persistent database service at prototype start | FAISS integration has not been tested; in-memory state is temporary and is lost on process restart |
| Page-level evidence and citations | Supports inspectable answers tied to a source page | A correct page/quote match may still not support the claim semantically |
| PyMuPDF text extraction | Qualified performance on sampled text-selectable PDFs | Scanned PDFs lack a usable text layer; OCR and reliable table relationships are outside scope |
| Single-PDF session boundary | Small, testable release surface | No two-document comparison or persistent cross-session index |

## Next validation points

- **Phase 2:** implement chunking, embeddings, and FAISS; evaluate 30 labelled queries with Recall@5 target at least 0.80, or document misses and conduct one focused revision.
- **Phase 3:** test answerable and unanswerable cases, semantic support for citations, safe abstention, and JSON validity after validation/retry.
- **Phase 4:** test restart behavior, failures, prompt injection, and end-to-end recovery.
