# Phase 0: Numeric Summary

**Record date:** 2026-10-16  
**Disposition:** Closed with a qualified outcome

## 1. PDF extraction (F1)

| Measurement | Recorded value |
| --- | ---: |
| PDFs audited | 7 |
| Text-bearing PDFs included in cross-parser diagnostic | 5 |
| Image-bearing course-note PDFs with no usable text layer detected by PyMuPDF/Poppler | 2 |
| Eligible pages compared (Poppler extracted at least 25 word tokens) | 381 |
| Weighted normalized-token agreement, PyMuPDF vs Poppler | 99.94% |
| Eligible pages below 95% agreement | 0 |
| PDFs whose page counts matched across the two parsers | 7/7 |

**Interpretation:** qualified evidence for ordinary text-selectable PDFs. The 99.94% is cross-parser agreement, not ground-truth extraction recall. OCR and correct table row/column relationships were not validated.

## 2. Local model access and latency (F5 excerpt workload)

| Measurement | Recorded value |
| --- | ---: |
| NIST excerpt-summary requests completed | 21/21 (100%) |
| Request errors | 0 |
| Median latency | 2.125 s |
| Nearest-rank P95 latency | 2.873 s |
| Maximum latency | 3.770 s |
| Paid model API spend | ₹0 |
| Answers rated broadly supported in first-pass qualitative review | 16/21 (76.19%) |
| Answers rated partial in first-pass qualitative review | 3/21 (14.29%) |
| Answers rated weak/misaligned in first-pass qualitative review | 2/21 (9.52%) |

The three qualitative categories total 21/21. They were a first-pass review, not a formal QA accuracy score.

## 3. Embedding smoke test

| Measurement | Recorded value |
| --- | ---: |
| Embedding requests | 5 |
| Vector dimensions | 768, stable across requests |
| Same-input cosine similarity | 1.000000 |
| Qualification query similarity to toy relevant document | 0.835738 |
| Qualification query similarity to unrelated document | 0.443205 |
| Toy relevance ordering | Pass |
| Reported median latency | 0.075 s |
| Maximum latency | 50.18 s |
| Other recorded slow request | 11.09 s |
| Paid API spend | ₹0 |

**Not tested by this smoke:** FAISS index operations, labelled retrieval Recall@5, or application integration.

## 4. Whole-document grounded-QA pilot

**Dataset:** one 3-page DevOps job-profile PDF; 21 labelled questions: 13 answerable, 8 unanswerable. Each full-run result below used the same labelled set.

| Metric | Original prompt | Strict v2 | Targeted v3 |
| --- | ---: | ---: | ---: |
| Requests completed | 21/21 (100%) | 21/21 (100%) | 21/21 (100%) |
| Expected status matched | 19/21 (90.48%) | 8/21 (38.10%) | 20/21 (95.24%) |
| Answerable questions marked answered | 13/13 (100%) | 0/13 (0%) | 13/13 (100%) |
| Correct abstentions on unanswerable questions | 6/8 (75%) | 8/8 (100%) | 7/8 (87.5%) |
| Mechanical citation checks passed, all cases | 15/21 (71.43%) | 21/21 (100%) | 16/21 (76.19%) |
| Median latency | 4.763 s | 2.595 s | 5.593 s |

The strict v2 result of 21/21 mechanical citation checks is not a quality pass: abstentions could pass without citations, while all 13 answerable questions were incorrectly abstained on.

### Targeted v3 citation recheck

| Measurement | Recorded value |
| --- | ---: |
| Case-level mechanical citation checks passed after offline typography-aware recheck | 17/21 (80.95%) |
| Remaining citation-mechanics failures | 4: A02, A13, U02, U03 |
| New model inference requests for offline recheck | 0 |
| Original model report overwritten | No |
| Expected-status mismatch remaining in targeted v3 | 1: U07 |

U07 was answered as if the vacancy were currently open, although the source only supports a historical invitation to apply. The 20/21 status match and 17/21 mechanical citation recheck are not factual-accuracy scores.

## 5. Phase 0 decision

| Item | Result |
| --- | --- |
| F1 extraction | Qualified pass for ordinary text-selectable PDFs |
| F5 local model access/latency | Measured for 21 NIST excerpt-summary requests; ₹0 paid API spend |
| Embedding endpoint/vector smoke | Basic smoke passed |
| Provisional embedding/index path | Local Ollama `nomic-embed-text` + in-memory FAISS |
| FAISS application integration/index operations | Not validated |
| Real retrieval quality / F2 | Not tested; Phase 2 gate remains open |
| Grounded-answer quality / F3 | Not demonstrated; Phase 3 gate remains open |
| End-to-end reliability / F6 | Not demonstrated; Phase 4 gate remains open |
| `qwen3.5:2b` approved as reliable grounded-QA model | No |

**Final disposition:** Phase 0 closed with a qualified outcome. The local QA candidate remains unapproved for reliable grounded answers; the embedding/index path is provisional until implementation and retrieval tests are completed.
