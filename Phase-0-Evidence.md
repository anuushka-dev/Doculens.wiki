# Phase 0 Evidence

This page summarizes the observations supporting the Phase 0 decision. Treat measured performance, mechanical checks, and semantic correctness as separate evidence classes.

## F1: PDF extraction

- Seven PDFs were audited; five text-bearing PDFs participated in the cross-parser diagnostic. Two image-bearing course-note PDFs had no usable text layer detected by PyMuPDF or Poppler.
- 381 pages met the Poppler threshold of at least 25 word tokens.
- Weighted normalized-token agreement between PyMuPDF and Poppler was 99.94%; no eligible page fell below 95%; page counts matched across all seven files.
- Manual spot checks found table text on the syllabus page, but correct table-cell/column relationships were not proven.

**Interpretation:** qualified evidence for ordinary text-selectable PDFs, not ground-truth expected-body-text recall.

## F5: local model access and latency

For 21 NIST excerpt-summary requests, 21/21 completed, median latency was 2.125 seconds, nearest-rank P95 was 2.873 seconds, maximum was 3.770 seconds, and paid API cost was ₹0. Initial qualitative review rated 16 broadly supported, three partial, and two weak/misaligned; this was not a formal QA score.

## Embedding smoke

The local `nomic-embed-text` endpoint returned 768-dimensional vectors. Same-input cosine similarity was 1.000000; the qualification query scored 0.835738 against its toy relevant document and 0.443205 against an unrelated document; the toy relevance ordering passed. Across five calls, median latency was 0.075 seconds and maximum latency was 50.18 seconds, with another slow call at 11.09 seconds. These outliers must remain visible.

This smoke did not test FAISS index operations or a labelled retrieval set. F2 remains a Phase 2 gate.

## Grounded-QA risk pilot

On the three-page DevOps document's 21 labelled questions (13 answerable, eight unanswerable), targeted prompt v3 completed 21/21 requests, matched expected status in 20/21 cases, correctly abstained on 7/8 unanswerable cases, and passed mechanical citation checks in 16/21 cases. Median latency was 5.593 seconds. U07 still incorrectly inferred that the vacancy was currently open based on a historical invitation.

An offline typography-aware recheck increased mechanical citation passes to 17/21 without new model calls; the remaining cases were A02, A13, U02, and U03. This was a diagnostic recheck, not the production validator or a factual-correctness score.

## Evidence interpretation rules

- Parser agreement is not ground-truth extraction recall.
- A successful model request is not evidence of a correct answer.
- A quotation matching extracted text is not proof that it entails the answer.
- Empty citations can inflate mechanical pass rates when abstentions are allowed.
- Keep these measurements separate in later evaluations.
