# Why This Decision

The Phase 0 choice prioritizes a small, inspectable prototype over infrastructure that would be premature for the current release boundary.

## Why local embeddings

The `nomic-embed-text` smoke test ran through the local Ollama endpoint without paid API calls. It returned stable 768-dimensional vectors, gave cosine similarity 1.0 for the same input, and ranked a qualification query above an unrelated toy document (0.835738 versus 0.443205). That justifies a **provisional local embedding path**, not a claim of retrieval effectiveness.

## Why in-memory FAISS

Release 1 processes one PDF per session. An in-memory index avoids adding a separate persistent vector-database service before there is evidence that persistence or multi-user indexing is needed. The trade-off is deliberate: an in-memory index would not survive process restart, and actual FAISS operations have not yet been validated in the application. Phase 2 must implement the index and measure retrieval against labelled questions before this choice is considered validated.

## Why not approve the QA model yet

The local Qwen pilot showed that requests complete at no paid API cost, but answerability and evidence grounding remain imperfect. In the targeted run, expected status matched in 20/21 cases, only 7/8 unanswerable questions were correctly abstained, and one answer inferred current vacancy status from an old invitation. The offline typography-aware citation recheck reached 17/21 mechanical case-level passes, which still does not establish factual correctness.

Therefore, `qwen3.5:2b` stays a candidate. Its grounded-answer quality must be tested under Phase 3's planned benchmark rather than being promoted based on latency or quote matching alone.

## Why close Phase 0 now

Phase 0's bounded scope is extraction and local model feasibility, plus documenting a provisional embedding/index route. Those scoped results are recorded. Keeping Phase 0 open for open-ended prompt tuning would blur its exit criteria with later retrieval and QA gates. The responsible conclusion is to close Phase 0 with limitations explicit and carry unresolved QA risk forward.
