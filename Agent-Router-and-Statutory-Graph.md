# Agent router and statutory hierarchy

AI agents and automated legal research tools locate controlling Reserve Bank of India documents in 3 or fewer static file reads through `index/agent_router/` and `index/url_shards/`, compiled by [src/rbi_pipeline/statutory_indexer.py](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/statutory_indexer.py) and [src/rbi_pipeline/indexer.py](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/src/rbi_pipeline/indexer.py). Instead of scanning 88,368 Markdown files, clients follow deterministic entity maps, circular reference dictionaries, 256-way URL hash shards, and causal graph edges.

## What is the 5-tier RBI statutory hierarchy?

The RBI issues binding Master Directions, operational circulars, consultative drafts, enforcement press releases, and routine market auction notices with different legal authority. `index/agent_router/TRIAGE_GUIDE.md` ranks document folders into 5 strict tiers so agents cite active controlling law before operational notices and never cite consultative drafts as binding law.

| Tier | Document Category (`data/...`) | Statutory Basis & Legal Weight | Primary Index Artifact |
| --- | --- | --- | --- |
| Tier 1 (Highest) | `data/Master-Directions/` | BR Act 1949 s.35A/s.21, RBI Act 1934 s.45JA/45L/45M/45W, FEMA 1999, PSS Act 2007, NHB Act 1987 | [`active_master_directions_by_entity.json`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/agent_router/active_master_directions_by_entity.json) |
| Tier 2 | `data/Notifications/`, `data/Circulars/` | Operational rules, repo/policy updates, interim amendments between annual consolidations | [`circular_ref_to_path.json`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/agent_router/circular_ref_to_path.json) |
| Tier 3 (Non-binding) | `data/Draft-Notifications-Guidelines/` | Consultative proposals open for stakeholder feedback; never cite as enforceable law | `index/by_category/Draft-Notifications-Guidelines.md` |
| Tier 4 (Enforcement) | `data/Press-Releases/` (Penal subset) | Monetary penalties and operational restrictions (`BR Act s.47A(1)(c)`, `RBI Act s.58G(1)(a)`) | `PENALIZES_UNDER` records in [`citation_and_consequence_graph.jsonl`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/agent_router/citation_and_consequence_graph.jsonl) |
| Tier 5 (Market Ops) | `data/Press-Releases/` (Market notices) | Daily LAF auctions, Treasury Bill cutoffs, Sovereign Gold Bond tranches, holiday calendars | `index/by_category/Press-Releases.md` |

## How do agents resolve a document in 3 or fewer tool calls?

Three static routes cover subject discovery, official circular citation lookup, and raw RBI or Hugging Face URL translation. All three avoid loading multi-megabyte master catalogs into a language-model context window.

1. Route A (by regulated entity and subject): Open [`active_master_directions_by_entity.md`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/agent_router/active_master_directions_by_entity.md) or `.json` (grouped across 8 entity buckets such as `Commercial Banks`, `NBFCs & ARCs`, `HFCs`, `UCBs`, `Payment System Operators`, `FEMA`, `Financial Markets`, and `Cross-Sectoral Governance`), pick the exact file path, and read the Markdown document.
2. Route B (by circular number such as `RBI/2017-18/15`): Look up the official string or normalized uppercase key in [`circular_ref_to_path.json`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/agent_router/circular_ref_to_path.json) to retrieve the relative `data/.../*.md` path, then check [`citation_and_consequence_graph.jsonl`](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/index/agent_router/citation_and_consequence_graph.jsonl) for `SUPERSEDES`, `AMENDS`, or `CITES` edges.
3. Route C (by direct RBI or Hugging Face PDF URL): Compute `hex = sha256(url.strip().lower()).hexdigest()[:2]`, fetch `index/url_shards/<hex>.json`, and look up the URL key directly (using the [standalone Python helper Gist](https://gist.github.com/imsovikde/02ddfa13fc1e20d2701d909b35893398) if needed).

## What does a resolved verified document look like on disk?

Each Markdown file under `data/` starts with YAML frontmatter recording `doc_id`, `category`, `year`, upstream `source_rbi_url` and `source_hf_url`, byte-level `pdf_sha256` and normalized LF `md_sha256` digests, page counts, and `verification_status`. Document bodies insert explicit `<!-- PAGE N -->` anchors so citations map directly back to source PDF pages. Inspecting `Master-Directions_2016_10192` (Liberalised Remittance Scheme) illustrates the exact frontmatter schema:

```yaml
---
doc_id: "Master-Directions_2016_10192"
title: "Master Direction - Liberalised Remittance Scheme (LRS) ( Updated as on September 06, 2024 )"
category: "Master-Directions"
year: 2016
source_rbi_url: "https://rbidocs.rbi.org.in/rdocs/notification/PDFs/03MD945692290C104C5595AEDAC89AE78788.PDF"
pdf_sha256: "986cd851b1e14de8a31eba2b032da142b12b1c7cd5b2330ba3cc7c0a116183e7"
md_sha256: "7c88c626f14aa1ab7283b9a0172f67822f24f0768a78c98248be7ebbe711844b"
total_pages: 21
native_pages: 21
ocr_pages: 0
conversion_engine: "firecrawl-anydoc 0.2.4"
converted_at_utc: "2026-11-13T11:51:32Z"
source: "hf"
source_hf_url: "https://huggingface.co/datasets/imsovikde/rbi-regulatory-archive-1991-2026/resolve/main/Master-Directions/2016/2016-01-04_Master-Direction_10192_Master%20Direction%20-%20Liberalised%20Remittance%20Scheme%20%28LRS%29%20%28%20Updated%20as%20on%20September%2006%2C%202024%20%29.pdf"
verification_status: "VERIFIED_LEVEL_5"
---
```

Notice that `index/by_category/<Category>.md` stores a compact directory table linking into `index/by_category/<Category>/<YYYY>[-partN].md` shards generated by [scripts/build_advanced_indexes.py](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/scripts/build_advanced_indexes.py) so every Markdown file stays small enough for rapid GitHub rendering and bounded LLM reads.
