# Crawler, weekly sync, and workflows

Automated delta ingestion runs twice a week via GitHub Actions, checking both the upstream Hugging Face dataset and live Reserve Bank of India endpoints, converting any new PDFs, rebuilding indexes and FTS5 bundles, verifying all 12 parity gates, and pushing one signed commit to `main`.

## How does the weekly RBI and Hugging Face sync pipeline work?

Workflow `02_weekly_rbi_hf_github_sync.yml` runs every Monday at 02:30 UTC (and `02_hf_fallback_sync.yml` delegates to it every Thursday at 02:30 UTC; `weekly_rbi_autonomous_sync.yml` provides manual dispatch). If neither source yields new documents and `force_rebuild_indexes` is false, downstream index, math-kernel, and FTS5 rebuilds exit cleanly without modifying files.

```mermaid
flowchart LR
    Cron["Mon / Thu 02:30 UTC Cron or Manual Dispatch"] --> HF["scripts/hf_scheduled_sync.py (Check HF Dataset Delta)"]
    Cron --> RBI["src/rbi_pipeline/rbi_crawler.py (6 RBI .aspx Endpoints)"]
    HF --> Dedup["Deduplicate by normalize_url() (HTTP/HTTPS Collapse)"]
    RBI --> Dedup
    Dedup --> Reg["scripts/register_new_documents.py (--fail-on-all-skipped)"]
    Reg -->|"Optional HF_TOKEN"| HFBack["Backfill PDF to Hugging Face"]
    Reg --> Conv["runner.py --no-commit (5-Stage Convert)"]
    Conv -->|"Zero Delta & Clean"| Done["Exit 0 Without Empty Commit"]
    Conv -->|"New Docs or Force Rebuild"| Build["build_advanced_indexes + metadata_sync + math_kernel + compile_sqlite_fts5"]
    Build --> Verify["verify_links.py + human_style_linter + audit_parity.py"]
    Verify --> Commit["generate_sync_commit_message.py + git commit -S + push HEAD:main"]
```

### How do the crawler and registration script prevent silent loss and path traversal?

`src/rbi_pipeline/rbi_crawler.py` crawls the 6 regulatory category endpoints in `_ENDPOINT_CATEGORY` / `RBI_INDEX_ENDPOINTS` (`Master-Directions`, `Notifications`, `Master-Circulars`, `Draft-Notifications-Guidelines`, `Circular-Index`, `Press-Releases`, alongside `Document-Host`) and restricts all fetches via `_ALLOWED_HOSTS` and `_is_rbi_pdf_url`. It excludes table footer PDFs using `_TableBGParser`, uses standard Python-urllib defaults (`hf_enumerator.py`) with HTML interstitial detection (`window["bobcmn"]`), and sanitizes `os.path.basename` after `unquote` inside `download_new_pdf` to block `../` traversal sequences. Passing `--fail-on-all-skipped` to `scripts/register_new_documents.py` returns exit code `1` whenever all fresh candidates fail PDF download so failed network runs never masquerade as zero delta.

## What do all 14 workflows in `.github/workflows/` do?

Repository automation splits privileged `GH_PAT` write jobs (`contents: write`) from read-only verification, security analysis, Copilot environment bootstrapping, and provenance-attested releases. Workflows that commit to `main` share concurrency group `rbi-markdown-conversion-pipeline` (`cancel-in-progress: false`) and check out `ref: main` so queued runs never rebase against stale state.

| Workflow File | Trigger | Scope & Key Responsibility |
| --- | --- | --- |
| [`ci.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/ci.yml) | Push / PR to `main`, manual | Unit tests (`unittest`), `human_style_linter` across docs, YAML/CFF/JSON-LD/XML checks, secret/path/`95 MiB` hygiene scan |
| [`verify_index_integrity.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/verify_index_integrity.yml) | Push / PR to `main`, manual | `verify_links.py`, `human_style_linter`, `audit_parity.py --no-write-audit` (`pull_request` concurrency per PR) |
| [`codeql.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/codeql.yml) | Push / PR to `main`, Fri 21:33 UTC | CodeQL (`Analyze (actions)` and `Analyze (python)`) with `security-events: write` |
| [`dependency-review.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/dependency-review.yml) | Pull requests to `main` | Fails PRs introducing `high` severity vulnerable dependency diffs |
| [`copilot-setup-steps.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/copilot-setup-steps.yml) | Manual / workflow file push | Provisions Python 3.11 + `zstandard` + `pyyaml` for GitHub Copilot Coding Agent |
| [`release.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/release.yml) | Push tag `v*`, manual input | Validates tag regex via `env:`, compiles `rbi_doc_mcp_fts5.sqlite.zst` + `.sha256`, runs `actions/attest@v4`, creates Release |
| [`quarterly_release.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/quarterly_release.yml) | 1st of Jan/Apr/Jul/Oct 00:00 UTC | Creates signed calendar tag `vYYYY.MM.0` if absent, triggering `release.yml` |
| [`02_weekly_rbi_hf_github_sync.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/02_weekly_rbi_hf_github_sync.yml) | Mondays 02:30 UTC, manual, `workflow_call` | Unified crawl, convert, index/FTS5 build, 12-gate verify, and single GPG-signed commit |
| [`02_hf_fallback_sync.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/02_hf_fallback_sync.yml) | Thursdays 02:30 UTC, manual | Secondary schedule calling `02_weekly_rbi_hf_github_sync.yml` |
| [`weekly_rbi_autonomous_sync.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/weekly_rbi_autonomous_sync.yml) | Manual dispatch | Thin dispatch alias calling `02_weekly_rbi_hf_github_sync.yml` |
| [`03_integrity_audit.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/03_integrity_audit.yml) | Sundays 03:00 UTC, manual | Runs `audit_parity.py`, commits changed `AUDIT.md` signed under shared `rbi-markdown-conversion-pipeline` concurrency |
| [`01_continuous_conversion.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/01_continuous_conversion.yml) | Every 6h (`15 */6 * * *`), manual | Exits early when `STATE.json:remaining_count == 0`; otherwise runs self-chaining batch conversion |
| [`00_bootstrap.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/00_bootstrap.yml) | Manual dispatch | Initial pipeline bootstrapper landing `_pipeline/bootstrap` scripts from Hugging Face |
| [`build_sqlite_fts5.yml`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/build_sqlite_fts5.yml) | Manual dispatch | Read-only artifact build (`contents: read`) uploading `rbi-doc-mcp-fts5-sqlite` |

Maintainer push workflows require four repository secrets (`GH_PAT` with `Contents: write` only, `GPG_PRIVATE_KEY` for RSA-4096 key `E3A0ABB6FBEC5840`, `GPG_PASSPHRASE`, and optional `HF_TOKEN`). Notice that `GH_PAT` intentionally lacks Workflows permission, so `.github/workflows/*.yml` edits never execute from automated bot runs (`src/rbi_pipeline/git_committer.py` also blocks touching `.github/workflows/`).
