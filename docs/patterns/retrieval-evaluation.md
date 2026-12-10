# Retrieval and search evaluation

Candidate pattern for the planned article-search pilot; not a claim of validated improvement.

## Architecture and contract

Keep authoritative content in its owning repository. Build a reproducible derived index from a pinned source revision; retain stable document IDs, paths/URLs, headings, content hashes, category and index version. Handle additions, edits and deletions; detect stale or partial indexes. Search returns bounded results with evidence references, ranking and coverage/status. Fetch canonical content before making consequential claims. Do not interpret a similarity score as calibrated confidence.

Prefer deterministic ingestion, indexing, filtering, scoring and metric calculation. Use the model for intent interpretation and semantic comparison. Begin with exact/title and lexical search; evaluate dense retrieval and hybrid fusion against that baseline before selecting a vector store or reranker. Choose Japanese tokenization and multilingual embeddings by local tests, not vendor claims. Keep backend and transport replaceable; MCP is optional, not the index itself.

## Pilot protocol

Build a versioned, human-reviewed query set with relevant article IDs and graded relevance where useful. Include exact terms, aliases, Japanese/English variants, paraphrases, cross-category ambiguity, related-but-not-equivalent concepts, and true no-match cases. Include known misses from real work. Split tuning and held-out evaluation; preserve the same corpus and query set across methods. A suggested initial pilot is 30–50 labeled queries, expandable when coverage is inadequate; this is not a universal minimum or statistical guarantee.

Measure at article level (deduplicate chunks):
- Recall@k: fraction of known relevant articles retrieved.
- Hit@k: fraction of answerable queries with at least one relevant hit.
- MRR: mean reciprocal rank of the first relevant result (zero for misses).
- nDCG@k: ranked quality using graded labels.
- No-match false-positive rate, stale/deleted result rate, latency (median and p95), indexing time and storage/cost.

Report k, query counts, corpus revision, method/configuration, and per-category failures. Exclude truly unanswerable queries from recall/MRR denominators and report them separately. Incomplete relevance labels limit recall interpretation. Check citations and source coverage independently of ranking; end-to-end article creation/update decisions require human-reviewed labels and separate evaluation.

Before tuning, agree on acceptance and rollback criteria against the measured baseline. Do not invent results or set universal numeric thresholds. Test incremental updates and deletion, restart/rebuild, unavailable service, bounded output and prompt injection in retrieved text. A failed index or service must not be reported as proof that an article does not exist.

## Handoff

The child owns corpus, scripts, fixtures, deployment, secrets, benchmark results and decisions. The factory owns this evaluation method. No storage provider, embedding model, MCP server or multi-agent architecture is mandated.
