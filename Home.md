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
