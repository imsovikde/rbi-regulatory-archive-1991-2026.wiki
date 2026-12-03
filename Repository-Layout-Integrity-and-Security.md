# Repository layout, 12-gate parity audit, and security

Every tracked file in `imsovikde/rbi-regulatory-archive-1991-2026` follows strict structural invariants: raw documents under `data/` stay immutable with cryptographic frontmatter parity, large ledgers and URL indexes stay sharded below `95 MiB`, Windows `MAX_PATH` paths normalize safely with `\\?\`, and every change on `main` enforces signed commits and 12 verification gates.

## How are corpus, manifest, index, and configuration directories organized?

The repository separates immutable RBI regulatory Markdown files (`data/`) from verification ledgers (`manifest/`), AI agent routing tables (`index/`, `llms*.txt`), SEO manifests (`seo/`), and core Python code (`src/rbi_pipeline/`, `scripts/`, `tests/`). Generated outputs (`index/`, `manifest/`, `seo/`, `*.zst`, `INDEX.md`, `AUDIT.md`, `PROGRESS.md`, `STATE.json`) are classified in [.gitattributes](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.gitattributes) so GitHub language bars accurately highlight Python.

```text
rbi-regulatory-archive-1991-2026/
├── README.md, INDEX.md, ARCHITECTURE.md, PROGRESS.md, AUDIT.md, STATE.json
├── llms.txt, llms-full.txt, llms-<6 categories>.txt, CITATION.cff, LICENSE, NOTICE
├── data/<Category>/<Year>/          # 88,368 Markdown docs + 167 INDEX.md files across 161 audited folders
├── index/
│   ├── agent_router/                # TRIAGE_GUIDE.md, AEO_REGULATORY_FAQ.md, Master Directions, ref map, DAG
│   ├── url_shards/<00..ff>.json     # 256 O(1) prefix shards keyed by sha256(url.lower())[:2]
│   ├── by_category/                 # 6 category TOC files + yearly/part shards
│   ├── by_year/                     # 1991.md (stub) plus 1992..2026 Markdown & JSON shards
│   ├── url_to_path_map.json         # Combined direct RBI + HF URL mapping
│   └── url_collisions.json          # 5,951 multi-category direct RBI URL collisions
├── manifest/
│   ├── sha256_conversion_ledger.csv # Master PDF_SHA256 <-> MD_SHA256 ledger
│   ├── hf_88236_inventory.jsonl     # Complete 88,368-PDF inventory synced from HF
│   ├── pdf_final_direct_urls.txt    # 81,960 direct RBI PDF URLs
│   ├── state_ef.bin                 # Elias-Fano state bit-vector
│   └── catalog/<YYYY>.jsonl         # Yearly metadata shards (1992..2026)
├── seo/                             # schema_org_dataset.jsonld & sitemap_index.xml
├── src/rbi_pipeline/                # Core converter, crawler, verifier, indexers, math_kernel
├── scripts/                         # audit_parity.py, verify_links.py, compile_sqlite_fts5.py, sync scripts
├── tests/                           # test_sync_pipeline.py (14 unit tests)
└── .github/                         # 14 workflows, dependabot.yml, copilot-instructions, agents, templates
```

## What do all 12 integrity audit gates (`scripts/audit_parity.py`) check?

Running `python scripts/audit_parity.py` evaluates 12 independent gates (`353,647/353,647` verified items on commit `33c63b353`, passing all 12 checks in `AUDIT.md`). Contributors validating pull requests pass `--pr-mode --no-write-audit` so Gate C does not reject fork/PR authors and `AUDIT.md` stays untouched in the working tree.

| Gate | Requirement Enforced in `scripts/audit_parity.py` | Contributor PR Mode (`--pr-mode`) |
| --- | --- | --- |
| Gate A (`check_a`) | Frontmatter schema (`REQUIRED_FRONTMATTER`) and LF body `md_sha256` match against ledger | Runs |
| Gate B (`check_b`) | Compact `STATE.json` (`< 5 KB`), `remaining_count == 0`, `pct == 100.0`, ledger count parity | Runs |
| Gate C (`check_c`) | Unit-separator (`%x1f`) git log check for `Souvik Dey imsovikde@gmail.com` + verified signature (`G` / `U`) | Skipped cleanly |
| Gate D (`check_d`) | `url_to_path_map.json` covers `pdf_final_direct_urls.txt` and all 256 `index/url_shards/*.json` exist | Runs |
| Gate E (`check_e`) | Zero broken relative Markdown links and clean percent-encoding across `index/by_category/**/*.md` and `index/by_year/*.md` | Runs |
| Gate F (`check_f`) | Non-empty `Category` column across all rows of `index/by_year/*.md` | Runs |
| Gate G (`check_g`) | Non-empty (`>= 50 bytes`) `INDEX.md` exists inside all 161 `data/<Category>/<Year>/` folders | Runs |
| Gate H (`check_h`) | Rejects oversized `manifest/master_catalog.jsonl` and requires `>= 30` shards in `manifest/catalog/*.jsonl` | Runs |
| Gate I (`check_i`) | Verifies all 6 routing artifacts exist and parse inside `index/agent_router/` | Runs |
| Gate J (`check_j`) | Validates `seo/schema_org_dataset.jsonld` (`@context`, `Dataset`, `converted_documents == done_count`) & `sitemap_index.xml` | Runs |
| Gate K (`check_k`) | Runs `human_style_linter` (`collect_target_files` + `lint_file`) across docs and agent routers | Runs |
| Gate L (`check_l`) | Runs `python -m src.rbi_pipeline.rbi_crawler --dry-run` verifying all 6 RBI index endpoints | Runs |

## How are branch protection, secrets hygiene, and vulnerability disclosures enforced?

Default branch `main` is protected by repository Ruleset `27313565` (enforcing `deletion`, `non_fast_forward`, `required_signatures`, `pull_request`, and required status checks `Test, Lint, Schema, and Hygiene`, `Verify Index Integrity`, `Analyze (python)`, and `Analyze (actions)`, with Admin role `actor_id: 5` `bypass_mode: "always"` for signed automation syncs). Every push and PR runs `ci.yml` checking for private keys, API tokens (`ghp_`, `github_pat_`, `hf_`, `AKIA`), local home-directory paths, `.env*` files, untracked ingest scripts, and `> 95 MiB` blobs. Private Vulnerability Reporting is enabled (`/security/advisories/new`), and RSA/SSH verification keys are published in [`.github/allowed_gpg_signers`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/allowed_gpg_signers) and [`.github/allowed_signers`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/allowed_signers).
