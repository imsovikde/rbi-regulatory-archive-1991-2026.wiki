# Frequently asked questions and troubleshooting

These answers address common questions about archive completeness (`1991.md` vs `1992-2026`), blocked-URL discovery counts, duplicate RBI URLs, running tests on Windows or contributor forks, and crawler resilience against WAF interstitials.

## Archive coverage and data quirks

### Why does `index/by_year/1991.md` show zero documents and why is there no `1991.json`?
The RBI digital inventory begins in 1992, with zero downloadable regulatory PDFs dated 1991. Keeping `index/by_year/1991.md` as an empty-year Markdown stub prevents 404 errors on 1991 links in `llms-full.txt` and `sitemap_index.xml`, while per-year JSON shards (`index/by_year/<YYYY>.json` and `manifest/catalog/<YYYY>.jsonl`) cover `1992` through `2026`.

### What is the difference between the `88,368` catalog documents and the `92,232-entry census`?
During initial RBI portal URL discovery, scripts recorded 3,864 non-PDF HTML endpoints or empty dead links as `BLOCKED` entries alongside 88,368 valid PDF URLs (`92,232` total). `manifest/catalog/<YYYY>.jsonl` catalogs only the 88,368 real downloadable documents (`100.0000%` converted) without fabricating stub files for blocked portal links.

### Why do 5,951 direct RBI PDF URLs appear in `index/url_collisions.json`?
The Reserve Bank of India frequently cross-posts a single PDF URL (for example a Master Direction PDF) simultaneously under Notifications, Circulars, or Press Releases. [`index/url_to_path_map.json`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/url_to_path_map.json) deterministically maps each URL to its first sorted path, while [`index/url_collisions.json`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/url_collisions.json) records all 5,951 URLs that resolve to two or more Markdown files.

## Running scripts, Windows compatibility, and pull requests

### Why does `python scripts/audit_parity.py` fail Gate C on a local feature branch or fork?
Gate C (`check_c`) inspects the commit author and cryptographic signature on `HEAD`, expecting `Souvik Dey <imsovikde@gmail.com>` for direct automation and maintainer commits on `main`, and writes today's UTC date to `AUDIT.md`. External contributors and feature branches should run `python scripts/audit_parity.py --pr-mode --no-write-audit`, which checks the other 11 gates while leaving Gate C and `AUDIT.md` cleanly untouched.

### Why do scripts fail without `\\?\` normalization or show SHA-256 mismatches on Windows?
Historical Reserve Bank of India Circular and Press Release titles can push relative paths under `data/` past Windows' legacy 260-character `MAX_PATH` threshold. Helpers in `scripts/audit_parity.py`, `scripts/verify_links.py`, and `src/rbi_pipeline/statutory_indexer.py` prepend `\\?\` on Windows and convert `\r\n` back to `\n` before computing `md_sha256` against frontmatter.

### What happens if `HF_TOKEN` is unset when running the weekly sync or local clone?
`HF_TOKEN` is only required to push newly discovered RBI PDFs back into `imsovikde/rbi-regulatory-archive-1991-2026` on Hugging Face (`scripts/register_new_documents.py`). Public downloads from Hugging Face, GitHub Markdown reading, `scripts/hf_scheduled_sync.py` dry-runs, and full local testing run cleanly with no token set.

### Why does `rbi_crawler.py` avoid custom browser User-Agents?
Earlier sync runs established that spoofed browser User-Agents triggered F5 BIG-IP ASM JavaScript challenges (`window["bobcmn"]`) from `rbidocs.rbi.org.in`. `hf_enumerator.py` and `rbi_crawler.py` therefore rely on honest `Python-urllib` defaults, exponential backoff with jitter, and explicit `%PDF` / HTML-challenge detection before writing bytes.
