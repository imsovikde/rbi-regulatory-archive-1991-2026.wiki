# Mathematical kernels and FTS5 storage

To keep query indexes fast and strictly under GitHub's per-file push limit across 88,368 documents, `src/rbi_pipeline/math_kernel/` implements three deterministic compact indexing engines alongside `scripts/compile_sqlite_fts5.py`, which packages the entire catalog and citation graph into a Zstandard-compressed SQLite FTS5 archive shipped on GitHub Releases.

## How do Engines M1, M2, and M3 compress lookups and trace validity?

Three focused Python kernel modules handle hash indexing, monotone integer bit-vectors, and statutory DAG propagation without heavy external dependencies. Each engine outputs compact deterministic representations verified during weekly index rebuilds and unit tests.

| Engine | Implementation File | Algorithm & Complexity | Tracked or Generated Artifact |
| --- | --- | --- | --- |
| Engine M1 (URL Arena) | [`src/rbi_pipeline/math_kernel/mphf_arena.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/math_kernel/mphf_arena.py) | 2-level Hash-Displace-Compress (CHD) `MinimalPerfectHash` over 32-bit FNV-1a (`seed=2166136261`) with prime slot padding (`next_prime`) | Fixed-width `[u8; 6]` unaligned struct layout matching TypeScript MCP shard runtime (`CATEGORIES`, `LEGAL_STATUS_MAP`) |
| Engine M2 (State Bit-Vector) | [`src/rbi_pipeline/math_kernel/elias_fano.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/math_kernel/elias_fano.py) | `EliasFano.encode` monotone integer sequence coding (`l = floor(log2(u / n))` lower bits + unary high-bit array with 64-bit `select1`) | `manifest/state_ef.bin` monotonic ledger index compression |
| Engine M3 (Validity DAG) | [`src/rbi_pipeline/math_kernel/jacobian_dag.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/math_kernel/jacobian_dag.py) | Nilpotent CSR graph & finite Neumann series `(I - A)^(-1) = sum(A^k)` (`det(I - A) = 1`) over directed regulatory edges | `SUPERSEDES` (`weight=1.0`), `PENALIZES_UNDER` (`0.8`), `AMENDS` (`0.5`), `CITES` (`0.2`) adjacency & TAT/penalty ledgers |

Look at [`tests/test_sync_pipeline.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/tests/test_sync_pipeline.py) (`test_mphf_arena_handles_prime_padded_slots`) for deterministic verification of the CHD hash displacement table under prime-padded bucket capacities.

## How is the release SQLite FTS5 bundle compiled and verified?

Running [scripts/compile_sqlite_fts5.py](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/scripts/compile_sqlite_fts5.py) reads every `manifest/catalog/*.jsonl` shard plus [`index/agent_router/citation_and_consequence_graph.jsonl`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/agent_router/citation_and_consequence_graph.jsonl) into a SQLite database using Write-Ahead Logging (`PRAGMA journal_mode = WAL;`). Both the weekly sync workflow and [.github/workflows/release.yml](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/release.yml) compress the output with `zstandard` (`level=12`) using `index/rbi_corpus.zdict` when present, publish `rbi_doc_mcp_fts5.sqlite.zst` and its `.sha256` checksum, and generate a SLSA build provenance attestation (`actions/attest@v4`).

| SQLite Table | Columns or Tokenizer | Source Data |
| --- | --- | --- |
| `documents` | `doc_id` (PK), `rbi_id`, `circular_no`, `title`, `category`, `pub_date`, `year`, `md_path`, `hf_pdf_url`, `rbi_source_url`, `sha256_pdf`, `token_count`, `legal_status`, `superseded_by`, `regulated_entities`, `statutes`, `aeo_summary` | `manifest/catalog/*.jsonl` |
| `documents_fts` | Virtual `fts5` over `circular_no`, `title`, `statutes`, `regulated_entities`, `aeo_summary` (`content='documents'`, `tokenize='porter unicode61'`) | Synchronized row-for-row with `documents` |
| `statutory_edges` | `source_doc_id`, `target_doc_id`, `edge_type`, `weight`, `effective_date` | `index/agent_router/citation_and_consequence_graph.jsonl` (with filename/ref ID resolution) |
| `consequences_ledger` | `doc_id`, `clause_ref`, `consequence_type`, `quantum_formula`, `tat_days`, `summary` | Schema table reserved for consequence records |
