# Roadmap, invariants, and governance

RBI Regulatory Archive 1991-2026 maintains clean open-source governance under `Apache-2.0`, clear attribution separating software from public government releases, verifiable signed releases with SLSA provenance, and repository customization for both human contributors and GitHub Copilot agents.

## What is on the 2026-2027 roadmap?

Active community work focuses on deepening regression tests around edge cases, refining statute-level graph resolution in SQLite FTS5 builds, and keeping static agent indexes compact as weekly releases grow. Follow or claim starter tasks in [Open Issues](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/issues) and share architecture proposals in [Roadmap Discussion #9](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/discussions/9).

1. [Issue #10 (good first issue)](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/issues/10): Add temporary-workspace unit tests verifying `index/by_year/1991.md` preservation inside `_build_llms_full_txt` (`indexer.py`) and `build_sitemap_index` (`dynamic_meta.py`).
2. [Issue #11 (good first issue)](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/issues/11): Add unit test fixtures for `scripts/verify_links.py` and stricter `authors` + SPDX `Apache-2.0` schema checks for `CITATION.cff` inside `ci.yml`.
3. [Issue #12 (help wanted)](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/issues/12): Extend statute-level `target_ref` classification and temporary-fixture unit tests inside `scripts/compile_sqlite_fts5.py` and `index/agent_router/citation_and_consequence_graph.jsonl`.
4. Ongoing quarterly provenance releases: Tag calendar versions (`vYYYY.MM.0`) via `quarterly_release.yml`, compiling `rbi_doc_mcp_fts5.sqlite.zst`, `.sha256`, and `actions/attest@v4` attestations automatically (starting with [v2026.12.0](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/releases/tag/v2026.12.0)).

## How are licensing, security disclosures, and AI coding agents governed?

Code, scripts, mathematical kernels, and index schemas are licensed under [Apache License 2.0](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/LICENSE), clarified by [NOTICE](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/NOTICE), while RBI source PDFs and regulatory texts remain public government publications over which no copyright is claimed. Bibliographic attribution follows [CITATION.cff](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/CITATION.cff) (`1.2.0`), and repository sponsorship links through [.github/FUNDING.yml](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/FUNDING.yml).

| Governance Area | Authoritative File | Key Policy or Standard |
| --- | --- | --- |
| Licensing & Public Texts | [`LICENSE`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/LICENSE), [`NOTICE`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/NOTICE) | `Apache-2.0` for pipeline & index tooling; zero copyright claimed on RBI texts |
| Security & Responsible Disclosure | [`SECURITY.md`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/SECURITY.md) | Private Vulnerability Reporting (`/security/advisories/new`); 48h ack and 7d triage SLA; explicit scope boundaries for `rbi.org.in` and `https://rbi-archive.pages.dev` |
| Contribution & Conduct Rules | [`CONTRIBUTING.md`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/CODE_OF_CONDUCT.md) | Immutable `data/`, signed commits, `< 95 MiB` file limit, `human_style_linter` & `--pr-mode` checks |
| Copilot & Agent Customization | [`AGENTS.md`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/AGENTS.md), [`.github/copilot-instructions.md`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/copilot-instructions.md) | Paired with 4 scoped `.github/instructions/*.instructions.md` files, 3 `.github/agents/*.agent.md` profiles, and `copilot-setup-steps.yml` |
