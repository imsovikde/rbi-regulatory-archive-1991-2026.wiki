# PDF conversion and verification pipeline

The conversion pipeline (`src/rbi_pipeline/converter.py`, `verifier.py`, and `runner.py`) turns untouched Reserve Bank of India PDF bytes into SHA-256-verified GitHub-Flavored Markdown files with YAML frontmatter. Heavy imports stay lazy inside functions so verification, indexing, and crawl modules import cleanly on Python 3.11+ without an OCR runtime installed.

## How do the 5 conversion stages transform each PDF?

Every PDF enters the pipeline as immutable raw bytes (`pdf_sha256` is always hashed before any repair attempt) and proceeds through deterministic extraction, selective raster OCR only when needed, structural validation, and LF body checksum generation. `Docling` and `MinerU` are excluded from the repository as ground-truth parsers because of layout-induced text mutation risks on statutory tables.

```mermaid
flowchart TD
    PDF["Untouched RBI or HF PDF Bytes"] --> S1["Stage 1: SHA-256 Hash and PyMuPDF Open"]
    S1 -->|"Open Fails"| GS["Ghostscript Stream Repair (Temp Buffer)"]
    GS --> S2
    S1 -->|"Open Succeeds"| S2["Stage 2: Per-Page Extraction (firecrawl-anydoc, fallback PyMuPDF)"]
    S2 --> DADensity Audit: below 30 alnum AND raster image OR NeedsOcrError?
    DA -->|"No (Native Text)"| S4
    DA -->|"Yes (Scanned Page)"| RAST["Stage 3: 300 DPI Rasterize via PyMuPDF"]
    RAST --> OCR1["RapidOCR (PP-OCRv5 ONNX Runtime)"]
    OCR1 -->|"Empty"| OCR2["Tesseract OCR (eng + hin tessdata)"]
    OCR1 -->|"Text Found"| S4
    OCR2 --> S4["Stage 4: verifier.verify_markdown (Frontmatter, Page Anchors, Tables, SymPy)"]
    S4 --> S5["Stage 5: YAML Frontmatter + LF Body md_sha256 -> data/{Category}/{Year}/{stem}.md"]
```

Look closely at the exact thresholds enforced in [src/rbi_pipeline/converter.py](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/converter.py) and [src/rbi_pipeline/verifier.py](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/verifier.py):

| Pipeline Stage | Module & Symbol | Exact Threshold or Constraint | Fallback or Failure Behavior |
| --- | --- | --- | --- |
| Stage 1 (Hash & Open) | `converter._load_pymupdf` | Hashes original PDF bytes (`pdf_sha256`) before repair | Runs one Ghostscript temp-buffer repair; marks `repair_attempted` without altering original bytes |
| Stage 2 (Native Text) | `converter._try_anydoc_page` | Runs `firecrawl-anydoc` single-page (`ocr='reject'`, never hosted) | Falls back to `PyMuPDF` page text and records fallback in `warnings` |
| Density Gate | `converter.DENSITY_MIN_ALNUM` | Triggers OCR when `< 30` alphanumeric chars and images exist | Also triggers on explicit `NeedsOcrError` from `anydoc` |
| Stage 3 (Selective OCR) | `converter.OCR_DPI` (`300`) | Rasterizes flagged pages only at 300 DPI; RapidOCR then Tesseract | Emits page anchor plus `<!-- OCR_EMPTY_PAGE -->` rather than inventing text |
| Stage 4 (Structural QA) | `verifier.verify_markdown` | Requires valid frontmatter, `<!-- PAGE N -->` 1..N order, balanced `|` rows | Formula parse via `sympy.sympify(..., evaluate=False)` (`<= 20` lines) logs `WARN:` only |
| Stage 5 (Body Digest) | `runner.py` / `audit_parity.py` | Normalizes body after closing `---` using `\r\n` to `\n` before `sha256` | Mismatch against `md_sha256` fails Gate A parity checks |

## How are modules organized under `src/rbi_pipeline/`?

The Python package separates PDF parsing, dataset enumeration, live RBI scraping, verified Git operations, index compilation, and AEO/style validation into single-purpose modules. Understanding module boundaries helps contributors pick the right test and lint targets before editing.

| Module | Primary Responsibility | Key Exports or Entrypoints |
| --- | --- | --- |
| [`converter.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/converter.py) | 5-stage deterministic PDF-to-Markdown converter | `_sanitize_doc_id`, `_try_anydoc_page`, document conversion functions |
| [`verifier.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/verifier.py) | Markdown frontmatter, page-anchor, table, density, and formula checker | `verify_markdown`, `FATAL_PREFIX`, `WARN_PREFIX` |
| [`runner.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/runner.py) | Batch conversion orchestrator, atomic `STATE.json` writes, `--no-commit` support | `main()` CLI (`--batch-size`, `--max-runtime-seconds`, `--force-rebuild-index`) |
| [`hf_enumerator.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/hf_enumerator.py) | Offline CSV/JSONL census iteration (`iter_inventory`) and public HF API reader | `CATEGORY_TO_FOLDER`, `FOLDER_TO_CATEGORY`, `download_pdf`, `hf_resolve_url` |
| [`rbi_crawler.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/rbi_crawler.py) | 6-endpoint RBI `.aspx` crawler, footer filtering, HTTP/HTTPS normalization, safe downloads | `RBI_INDEX_ENDPOINTS`, `discover_new`, `download_new_pdf`, `derive_canonical_name` |
| [`git_committer.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/git_committer.py) | Identity lock (`Souvik Dey <imsovikde@gmail.com>`), `commit.gpgsign` assertion, rebase-push | `configure_identity`, `commit_batch`, `verify_last_commit` |
| [`indexer.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/indexer.py) | Rebuilds `llms.txt`, `llms-full.txt`, `INDEX.md`, URL map, 256 URL shards, year catalogs, `README.md` progress | `build_all`, `_build_url_shards`, `update_readme_progress` |
| [`statutory_indexer.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/statutory_indexer.py) | Builds 5-tier triage guide, active Master Directions index, ref map, and citation graph JSONL | `build_agent_router`, `md_path_for` |
| [`dynamic_meta.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/dynamic_meta.py) | Generates `seo/schema_org_dataset.jsonld`, `seo/sitemap_index.xml`, repo metadata payload | `get_archive_metrics`, `build_schema_org_jsonld`, `build_repo_metadata_payload` |
| [`metadata_sync.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/metadata_sync.py) | Updates `<!-- DYNAMIC_STATS_START/END -->` blocks and `CITATION.cff` titles/abstracts | `compute_live_metadata`, `sync_all_metadata`, `main` |
| [`seo_aeo_engine.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/seo_aeo_engine.py) | Compiles `index/agent_router/AEO_REGULATORY_FAQ.md` with verified relative links | `build_aeo_faq` |
| [`human_style_linter.py`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/human_style_linter.py) | Enforces zero em/en dashes, zero prose ` -- `, zero banned AI terms across docs | `collect_target_files`, `lint_text`, `main` |
