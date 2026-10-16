# DocuLens Wiki

This wiki records DocuLens scope, implementation notes, architecture decisions, measured feasibility evidence, and acceptance gates. It distinguishes implemented behavior from provisional design choices and experiments that have not yet passed a quality gate.

## Project scope

Release 1 targets one English, text-selectable PDF per session. The system is intended to extract page-level text, retrieve supporting passages, answer only when there is sufficient evidence, cite source pages, abstain otherwise, and optionally return schema-validated JSON.

OCR for scanned PDFs, general diagram understanding, two-document comparison, web search, multi-agent execution, and production-readiness claims are out of scope for Release 1. Extracted table text does not guarantee correct row/column relationships.

## Phase 0

**[Phase 0: Feasibility](Phase-0-Feasibility)** is closed with a qualified outcome as of 16 October 2026.

- [Decision](Phase-0-Decision)
- [Why This Decision](Why-This-Decision)
- [Conclusion](Phase-0-Conclusion)
- [Evidence](Phase-0-Evidence)
- [Architecture and Trade-offs](Architecture-and-Trade-offs)

## Current state

The FastAPI health and PDF extraction routes are implemented. The provisional path for subsequent retrieval work is local Ollama `nomic-embed-text` plus in-memory FAISS. The FAISS application integration and real retrieval quality are not yet validated. Grounded-answer reliability for `qwen3.5:2b` remains unproven; do not treat request success or mechanical quote matching as proof of factual correctness.

<!-- BEGIN DOCULENS PHASE 0 NUMERIC SUMMARY -->

## Phase 0: numeric result summary

**Record date:** 2026-10-16 · **Disposition:** Closed with a qualified outcome

| Measurement | Observed value |
| --- | ---: |
| PDFs audited | 7 |
| PDFs in cross-parser comparison | 5 |
| Eligible pages compared | 381 |
| Weighted PyMuPDF/Poppler normalized-token agreement | 99.94% |
| Eligible pages below 95% agreement | 0 |
| NIST excerpt-summary requests completed | 21/21 |
| NIST excerpt median / P95 / maximum latency | 2.125 s / 2.873 s / 3.770 s |
| Paid model API spend in excerpt benchmark | ₹0 |
| Embedding vector dimensions | 768 |
| Same-input embedding cosine similarity | 1.000000 |
| Toy relevant / unrelated similarity | 0.835738 / 0.443205 |
| Embedding smoke reported median / maximum latency | 0.075 s / 50.18 s |
| Targeted-v3 QA expected-status matches | 20/21 (95.24%) |
| Targeted-v3 correct abstentions | 7/8 (87.5%) |
| Targeted-v3 mechanical citation checks | 16/21 (76.19%) |
| Offline citation recheck | 17/21 (80.95%), no model calls |
| Remaining targeted-v3 status error | U07: unsupported current-vacancy inference |

**Decision:** provisional path is local Ollama `nomic-embed-text` + in-memory FAISS. FAISS operations and real retrieval Recall@5 have not been validated. Grounded QA for `qwen3.5:2b` is not demonstrated.

## Pages

- [Phase 0: Numeric Summary](Phase-0-Feasibility)
- [Decision](Phase-0-Decision)
- [Why This Decision](Why-This-Decision)
- [Conclusion](Phase-0-Conclusion)
- [Evidence](Phase-0-Evidence)
- [Architecture and Trade-offs](Architecture-and-Trade-offs)

<!-- END DOCULENS PHASE 0 NUMERIC SUMMARY -->
