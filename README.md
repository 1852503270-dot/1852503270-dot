# Hi, I'm Alex 👋

Automation engineer from Shenzhen, China. I build browser automation tools, data pipelines, and AI-powered utilities that remove repetitive work.

Open to freelance projects on Upwork: **web automation / data pipelines / AI workflow integration**.

## 🔧 What I work with

- **Browser & task automation** — Python + DrissionPage (Chromium) and Playwright, persisted login sessions, scheduled runs, selector fallbacks with screenshot-on-failure debugging
- **Data extraction & image tooling** — saved HTML pages to validated CSV / SQLite records with dedupe and resume; bulk OpenCV processing of product photos from the command line
- **Data pipelines** — scrape → transcribe → clean → index into SQLite + an Obsidian-compatible Markdown knowledge base; ID-level dedup and resumable incremental runs
- **AI integration** — OpenAI-compatible LLM APIs, plus image generation/editing backends (Doubao Seedream, OpenAI, Gemini) with a local, no-API-key fallback engine
- **Web service & UI** — FastAPI HTTP APIs served with a single-file vanilla-JS frontend (no framework, no build step)

## 📌 Featured projects

| Project | What it does |
|---|---|
| [social-media-automation-agent](https://github.com/1852503270-dot/social-media-automation-agent) | Session-persistent publishing automation: login-state validation before every batch, batch LLM captions, daily scheduled publishing guarded by a process lock, auto screenshot + log per failed step |
| [media-data-pipeline](https://github.com/1852503270-dot/media-data-pipeline) | Scrape → transcribe → clean → index: SQLite index plus Markdown knowledge base, ID-level dedup, resumable runs, per-file verification |
| [ai-image-recolor-tool](https://github.com/1852503270-dot/ai-image-recolor-tool) | Garment recoloring for product photos: local browser UI, dual engine (local OpenCV + 3 AI backends), batch image × color requests, 28 automated tests |
| [web-data-extraction-toolkit](https://github.com/1852503270-dot/web-data-extraction-toolkit) | Saved HTML pages to validated, de-duplicated records in CSV + SQLite: per-row validation with a failure report, dedupe by URL, atomic-write resume state — 50 tests, CI green on Python 3.12 |
| [product-image-batch-cli](https://github.com/1852503270-dot/product-image-batch-cli) | Bulk product-photo preparation CLI (OpenCV): optional border trim, square padding, fixed-size resize, per-file manifest, failure report and contact sheet — 46 tests, CI green on Python 3.12 |
| [browser-monitor-playwright](https://github.com/1852503270-dot/browser-monitor-playwright) | Playwright browser monitoring: saved login-state reuse, scheduled polling with change detection, retry with failure screenshots — 47 tests, including 6 real-browser integration tests, CI green on Python 3.12 |

## ✅ Verify it yourself

Every repo runs offline — no API key, no account, no external site. Run the commands inside a clone of each repo, after `pip install -r requirements.txt`:

```bash
# ai-image-recolor-tool — 28 automated checks: color math, background detection, full HTTP API round-trip
python tests/test_all.py          # prefix with NO_BROWSER=1 on headless machines

# media-data-pipeline — sample feed -> real SQLite index + Markdown vault
python src/demo.py

# social-media-automation-agent — caption parsing -> classification -> image match -> publish plan
python src/demo.py

# web-data-extraction-toolkit — 50 offline tests: parsing, validation, dedupe, export, resume, CLI end-to-end
pytest

# product-image-batch-cli — 46 offline tests on synthetic images
pytest -q

# browser-monitor-playwright — 47 tests; the 6 integration tests drive a real Chromium against a local demo site
python -m playwright install chromium    # required: without a browser the 6 integration tests are skipped
python -m pytest -v                      # tests only talk to 127.0.0.1
```

## 📫 Contact

- GitHub Issues: welcome for project inquiries
