# MCP server, web portal, and AEO feeds

Beyond reading files in Git, callers can query the archive over the Model Context Protocol (`https://rbi-archive.pages.dev/mcp` or `npx rbi-doc-mcp --local`), explore regulations in a browser at [`https://rbi-archive.pages.dev`](https://rbi-archive.pages.dev), or ingest standardized `llmstxt.org`, Schema.org JSON-LD, and `CITATION.cff` feeds maintained in the repository root and `seo/`.

## What MCP tools and access tiers are exposed publicly?

The remote Streamable HTTP endpoint (`https://rbi-archive.pages.dev/mcp`) and offline CLI (`npx rbi-doc-mcp --local`) share eight regulatory lookup tools built over static BM25F (`k1 = 1.2`, `b = 0.75`), semantic embeddings, and statutory validity graphs, documented in full in [mcp-guide.md](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/mcp-guide.md). Remote OAuth 2.1 + PKCE (`S256`) supports instant anonymous read-only sessions (`30 req/min`) and free registered accounts (`120 req/min` plus `rbi:code_mode`), while `--local` runs locally with no remote API rate limit.

| MCP Tool Name | Regulatory Function | Remote HTTP (`/mcp`) | Local CLI / Stdio (`--local`) |
| --- | --- | --- | --- |
| `search_rbi_regulations` | Hybrid BM25F + 128-dim semantic search with `category`, `year`, and `statute` filters | Enabled | Enabled (`npx rbi-doc-mcp --search`) |
| `fetch_rbi_markdown` | Full SHA-256-verified Markdown text retrieval by `doc_id` | Enabled | Enabled (GitHub Raw + HF fallback) |
| `resolve_rbi_doc` | Resolve `RBI/YYYY-YY/...`, `DOR.No...`, `DBOD.No...`, or URLs to metadata | Enabled | Enabled (`npx rbi-doc-mcp --resolve`) |
| `trace_statutory_consequences` | Traverse `SUPERSEDES`, `AMENDS`, `REPEALS`, `CITES` edges, penalties, and TATs | Enabled | Enabled |
| `verify_circular_validity` | Point-in-time status (`ACTIVE`, `SUPERSEDED`, `REPEALED`) for any `YYYY-MM-DD` date | Enabled | Enabled (`npx rbi-doc-mcp --validity`) |
| `format_court_citation` | Generate formatted court citations with circular ref, authority, and SHA-256 | Enabled | Enabled |
| `rag_query_rbi_provisions` | Clause-level Content-Defined Chunked (CDC) passage retrieval | Enabled | Remote HTTP focus |
| `rbi_doc_execute_code` | Single-turn sandboxed JavaScript helper (`sdk.search`, `sdk.resolve`, `sdk.checkValidity`, ...) | Registered (`rbi:code_mode`) | Remote HTTP only |

Client setup snippets for Claude Desktop, Cursor, VS Code / GitHub Copilot, and Windsurf are collected in [rbi_mcp_clients.json Gist](https://gist.github.com/imsovikde/941086d5423be658a98407aa6a526732).

## How do `llms.txt`, `schema_org_dataset.jsonld`, and `CITATION.cff` stay synchronized?

Answer engines, coding agents, and dataset indexers read [`llms.txt`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/llms.txt), [`llms-full.txt`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/llms-full.txt), 6 category feeds (`llms-master_directions.txt`, `llms-circulars.txt`, `llms-notifications.txt`, `llms-master_circulars.txt`, `llms-draft_notifications_guidelines.txt`, `llms-press_releases.txt`), [`CITATION.cff`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/CITATION.cff), [`seo/schema_org_dataset.jsonld`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/seo/schema_org_dataset.jsonld), [`seo/sitemap_index.xml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/seo/sitemap_index.xml), and [`robots.txt`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/robots.txt). Three Python modules keep these synchronized automatically after any corpus update:

1. `src/rbi_pipeline/indexer.py` generates `llmstxt.org`-structured `llms.txt` and `llms-full.txt` linking directly to fetchable `.md`, `.json`, `.jsonl`, and `.csv` files (including `index/by_year/1991.md` and the 6 `llms-*.txt` feeds), updates `README.md` between `<!-- PROGRESS-START/END -->`, and preserves `<!-- DYNAMIC_STATS_START/END -->` in `INDEX.md`.
2. `src/rbi_pipeline/metadata_sync.py` computes live `total_documents`, `converted_documents`, percentage, and per-category counts from `manifest/catalog/*.jsonl`, updates `<!-- DYNAMIC_STATS_START/END -->` in `README.md`, `INDEX.md`, and `ARCHITECTURE.md` (keeping `llms.txt` compliant without trailing statistics tables), and updates `CITATION.cff` (`title`, `abstract`, `date-released`) in place while preserving `Apache-2.0` and CFF `1.2.0` author fields.
3. `src/rbi_pipeline/dynamic_meta.py` and `scripts/build_advanced_indexes.py` emit valid `schema.org` `Dataset` JSON-LD (`license: Apache-2.0`, `Place` India, direct `raw.githubusercontent.com` `DataDownload` entries), include `1991.md` in `seo/sitemap_index.xml`, and allow `GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, and `Applebot-Extended` in `robots.txt`.
