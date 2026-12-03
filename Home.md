# RBI Regulatory Archive wiki

RBI Regulatory Archive 1991-2026 (`imsovikde/rbi-regulatory-archive-1991-2026`) is an `Apache-2.0` Python 3.11+ pipeline, deterministic statutory index, and SHA-256-verified GitHub-Flavored Markdown mirror of 88,368 publicly downloadable Reserve Bank of India (RBI) regulatory PDFs spanning 1992 through 2026 within the 1991-2026 archive timeline. Each Markdown file maintains 1:1 path parity with the byte-identical upstream PDF dataset on [Hugging Face](https://huggingface.co/datasets/imsovikde/rbi-regulatory-archive-1991-2026), embeds `pdf_sha256` and `md_sha256` digests in YAML frontmatter, and feeds an interactive web portal, Streamable HTTP MCP server (`https://rbi-archive.pages.dev/mcp`), and local CLI (`npx rbi-doc-mcp --local`).

> **Authorized scope and intended use:** The crawl and indexing utilities in this repository (`src/rbi_pipeline/rbi_crawler.py`, `src/rbi_pipeline/hf_enumerator.py`, `scripts/hf_scheduled_sync.py`, and weekly GitHub Actions sync workflows) exist solely to mirror, verify checksums for, and index public regulatory releases on `rbi.org.in`, `www.rbi.org.in`, `rbidocs.rbi.org.in`, and the paired public Hugging Face dataset. Collection scripts enforce host checks (`_ALLOWED_HOSTS` and `_is_rbi_pdf_url`) and exponential backoff with jitter, and are not intended for high-rate scanning, denial of service, or authentication bypass.

## What surfaces make up the RBI Regulatory Archive?

The archive pairs static Git-hosted Markdown and sharded JSON indexes with automated verification gates, release-built SQLite FTS5 bundles, and live Model Context Protocol (MCP) endpoints so users and AI coding agents can read regulations without scraping RBI HTML tables. Source code, mathematical kernels, scripts, and schemas are licensed under `Apache-2.0`, while regulatory texts remain public RBI releases.

| Surface | Canonical Target | Primary Capability |
| --- | --- | --- |
| GitHub Corpus & Indexes | [`imsovikde/rbi-regulatory-archive-1991-2026`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026) | 88,368 verified Markdown documents, 256 URL hash shards, causal graph JSONL, and Python pipeline |
| Hosted Web Portal | [`https://rbi-archive.pages.dev`](https://rbi-archive.pages.dev) | Browser BM25F search terminal, statutory corpus visualizer, validity verifier, and citation formatter |
| Streamable HTTP MCP | `https://rbi-archive.pages.dev/mcp` | Remote MCP 2025-06-18 endpoint exposing 8 tools, OAuth 2.1 + PKCE, and `rbi_doc_execute_code` |
| Local Stdio MCP & CLI | `npx rbi-doc-mcp --local` | Offline-capable Node.js 18+ CLI and local `stdio` MCP server backed by cached static shards |
| Source PDF Dataset | [Hugging Face Dataset](https://huggingface.co/datasets/imsovikde/rbi-regulatory-archive-1991-2026) | Byte-identical source PDFs mirrored across the 6 canonical RBI document categories |
| Compressed FTS5 Release | [Release `v2026.12.0`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/releases/tag/v2026.12.0) | Zstandard-compressed SQLite FTS5 database (`rbi_doc_mcp_fts5.sqlite.zst`) with SLSA provenance |

## What guides are in the RBI Regulatory Archive wiki?

These nine guides cover first-time quickstarts, the 5-stage PDF converter, deterministic agent triage, mathematical kernels, MCP client integration, automated weekly sync workflows, 12-gate cryptographic auditing, common troubleshooting questions, and contribution governance. Every file reference and command traces directly to verified source code on `main`.

1. [Getting Started](Getting-Started): Connect Claude, Cursor, VS Code, or Windsurf to `https://rbi-archive.pages.dev/mcp`, query from the terminal with `npx rbi-doc-mcp --local`, or clone and run the local Python verification suite without secrets.
2. [PDF Conversion & Verification Pipeline](PDF-Conversion-and-Verification-Pipeline): Trace all 5 stages across `converter.py`, Ghostscript stream repair, `firecrawl-anydoc` and PyMuPDF native extraction, RapidOCR/Tesseract selective OCR, and `verifier.py` checks.
3. [Agent Router & Statutory Graph](Agent-Router-and-Statutory-Graph): Navigate the 5-tier RBI legal hierarchy, O(1) URL hash shards (`sha256(url.lower())[:2]`), `circular_ref_to_path.json`, and causal graph records in 3 or fewer calls.
4. [Mathematical Kernels & FTS5 Storage](Mathematical-Kernels-and-FTS5-Storage): Inspect CHD Minimal Perfect Hash (`mphf_arena.py`), Elias-Fano succinct bit-vectors (`elias_fano.py`), nilpotent Neumann DAG (`jacobian_dag.py`), and `compile_sqlite_fts5.py`.
5. [MCP Server, Web Portal & AEO Feeds](MCP-Server-Portal-and-AEO-Feeds): Review all 8 MCP tools, OAuth tiers, companion Gists, `llms.txt` and `llms-full.txt` (`llmstxt.org`), Schema.org Dataset JSON-LD, and `CITATION.cff` synchronization.
6. [Crawler, Weekly Sync & Workflows](Crawler-Sync-and-Workflows): Understand Monday and Thursday RBI/Hugging Face delta crawls, `register_new_documents.py`, all 14 GitHub Actions workflows, secret isolation, and shared concurrency.
7. [Repository Layout, Parity & Security](Repository-Layout-Integrity-and-Security): Examine `data/`, `manifest/`, `index/`, Windows `MAX_PATH` (`\\?\`) handling, all 12 gates of `scripts/audit_parity.py`, CodeQL, Ruleset `27313565`, and PGP/SSH commit signing.
8. [FAQ & Troubleshooting](FAQ-and-Troubleshooting): Resolve the `1991.md` empty-year stub, the `3,864` blocked-URL discovery count, `5,951` URL collisions, `--pr-mode --no-write-audit` for forks, and `HF_TOKEN` backfill fallbacks.
9. [Roadmap & Governance](Roadmap-and-Governance): Review open starter issues `#10`-`#12`, Roadmap Discussions `#9`, release provenance (`actions/attest@v4`), Copilot coding-agent files, `Apache-2.0` licensing, and security SLA rules.

## Who is this archive for and is it affiliated with the Reserve Bank of India?

This project serves legal researchers, compliance engineers, financial-services developers, and AI agent builders who need deterministic, verifiable Reserve Bank of India regulatory texts in Markdown rather than fragile web scrapers or raw PDFs. It is an independent open-source archive maintained by Souvik Dey (`imsovikde@gmail.com`) and is not affiliated with, endorsed by, or sponsored by the Reserve Bank of India.
