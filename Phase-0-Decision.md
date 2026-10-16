# Phase 0 Decision

**Decision date:** 16 October 2026  
**Status:** Closed with a qualified outcome

## Selected prototype path

For Release 1, proceed with **local Ollama `nomic-embed-text` plus an in-memory FAISS index**, scoped to one English, text-selectable PDF per session. Keep `qwen3.5:2b` as a local QA candidate only; do not describe it as reliable for grounded answers.

## Gate disposition

| Item | Decision | Evidence boundary |
| --- | --- | --- |
| F1, PDF extraction | Qualified pass | 381 eligible pages across five text-bearing PDFs showed 99.94% weighted normalized-token agreement between PyMuPDF and Poppler. This is cross-parser agreement, not ground-truth recall. |
| F5, local model access and cost | Scoped access/latency sub-gate passed | 21/21 NIST excerpt-summary requests completed; median 2.125 s, nearest-rank P95 2.873 s, maximum 3.770 s, and ₹0 paid API spend. This is not a QA-quality pass. |
| Embedding smoke | Basic smoke passed | `nomic-embed-text` returned stable 768-dimensional vectors and passed one toy similarity-ordering check. The smoke did not validate FAISS operations or retrieval quality. |
| Grounded QA | Not demonstrated | The targeted 21-question pilot still answered one unanswerable current-status question incorrectly. Mechanical citation checks are not semantic entailment. |

## Scope boundary

The first release remains limited to one English, text-selectable PDF per session. OCR for scanned PDFs, general diagram understanding, multi-document comparison, web search, multi-agent execution, and production-readiness claims are excluded. Extracting table text does not establish faithful row/column structure.

## Not passed

F2 retrieval quality belongs to Phase 2. F3 grounded Q&A and JSON quality belongs to Phase 3. F6 end-to-end reliability and guardrails belongs to Phase 4. Phase 0 closure must not be represented as passing those later gates.
