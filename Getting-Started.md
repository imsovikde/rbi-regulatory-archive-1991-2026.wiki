# Getting started with RBI Regulatory Archive

RBI Regulatory Archive 1991-2026 runs on Python 3.11 or newer for local verification and pipeline development, Node.js 18 or newer for `npx rbi-doc-mcp --local`, and any MCP-compatible client over HTTPS at `https://rbi-archive.pages.dev/mcp`. You do not need to clone the 88,368-file Git repository to search regulations, verify circular validity, or resolve circular numbers.

## How do I search regulations or connect MCP in under 60 seconds?

AI assistants and terminal users can query all 88,368 documents immediately through the hosted Streamable HTTP endpoint (`https://rbi-archive.pages.dev/mcp`) or the offline-capable `rbi-doc-mcp` npm CLI. Both interfaces read precomputed BM25F, validity DAG, and SHA-256 citation indexes without scraping `rbi.org.in`.

```bash
# Option A: Add the hosted Streamable HTTP MCP server to Claude Code
claude mcp add --transport http rbi-archive https://rbi-archive.pages.dev/mcp

# Option B: Run direct terminal queries or the local stdio MCP server (Node.js >= 18)
npx rbi-doc-mcp --local
npx rbi-doc-mcp --search "Know Your Customer Master Direction"
npx rbi-doc-mcp --resolve "RBI/2017-18/15"
npx rbi-doc-mcp --validity "rbi_081878" 2026-01-01
```

For pre-formatted JSON blocks covering Claude Desktop, Cursor (`.cursor/mcp.json`), VS Code (`.vscode/mcp.json`), and Windsurf (`~/.codeium/windsurf/mcp_config.json`), use the [companion MCP client JSON Gist](https://gist.github.com/imsovikde/941086d5423be658a98407aa6a526732) or [mcp-guide.md](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/mcp-guide.md). If you only need a lightweight Python 3.11+ script to resolve an RBI PDF URL or circular number against GitHub Raw shards without Node.js, use the [companion lookup Python Gist](https://gist.github.com/imsovikde/02ddfa13fc1e20d2701d909b35893398).

## How do I clone, test, and verify the repository as a developer?

Developers working on the Python pipeline, index builders, math kernels, tests, or documentation need Git and Python 3.11+ with `zstandard` and `pyyaml`. All unit tests, style linters, relative-link checks, and PR-mode parity audits pass locally with zero API tokens, `.env` files, or release signing keys.

```bash
git clone https://github.com/imsovikde/rbi-regulatory-archive-1991-2026.git
cd rbi-regulatory-archive-1991-2026
pip install zstandard pyyaml

# 1. Run unit tests (14 tests covering crawler, dedup, math kernels, metadata, traversal)
python -m unittest discover -s tests -v

# 2. Enforce humanizer prose standards across root docs, indexes, and agent router markdown
python -m src.rbi_pipeline.human_style_linter

# 3. Verify every local relative link across README.md, INDEX.md, and index/**/*.md
python scripts/verify_links.py

# 4. Run the 12-gate parity audit in read-only contributor mode (skips Gate C author lock and keeps AUDIT.md clean)
python scripts/audit_parity.py --pr-mode --no-write-audit
```

To run PDF conversion or OCR stages locally (`src/rbi_pipeline/converter.py` and `src/rbi_pipeline/verifier.py`), install the extraction dependencies used directly in code and CI:

```bash
pip install firecrawl-anydoc pymupdf huggingface_hub httpx tenacity tqdm rapidocr-onnxruntime onnxruntime sympy
```

System packages `tesseract-ocr`, `tesseract-ocr-eng`, `tesseract-ocr-hin`, and `ghostscript` handle secondary OCR and stream repair when present on `PATH`. See [Contributing guidelines](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/CONTRIBUTING.md) and [CI Verification workflow](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026/blob/main/.github/workflows/ci.yml) for PR requirements.
