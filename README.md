# Hi, I'm Alex 👋

Automation engineer from Shenzhen, China. I build browser automation tools, data pipelines, and AI-powered utilities that remove repetitive work.

Open to freelance projects on Upwork: **web automation / data pipelines / AI workflow integration**.

## 🔧 What I work with

- **Browser & task automation** — Python + DrissionPage (Chromium), persisted login sessions, scheduled runs, selector fallbacks with screenshot-on-failure debugging
- **Data pipelines** — scrape → transcribe → clean → index into SQLite + an Obsidian-compatible Markdown knowledge base; ID-level dedup and resumable incremental runs
- **AI integration** — OpenAI-compatible LLM APIs, plus image generation/editing backends (Doubao Seedream, OpenAI, Gemini) with a local, no-API-key fallback engine
- **Web service & UI** — FastAPI HTTP APIs served with a single-file vanilla-JS frontend (no framework, no build step)

## 📌 Featured projects

| Project | What it does |
|---|---|
| [social-media-automation-agent](https://github.com/1852503270-dot/social-media-automation-agent) | Session-persistent publishing automation: login-state validation before every batch, batch LLM captions, daily scheduled publishing guarded by a process lock, auto screenshot + log per failed step |
| [media-data-pipeline](https://github.com/1852503270-dot/media-data-pipeline) | Scrape → transcribe → clean → index: SQLite index plus Markdown knowledge base, ID-level dedup, resumable runs, per-file verification |
| [ai-image-recolor-tool](https://github.com/1852503270-dot/ai-image-recolor-tool) | Garment recoloring for product photos: local browser UI, dual engine (local OpenCV + 3 AI backends), batch image × color requests, 28 automated tests |

## ✅ Verify it yourself

All three repos ship an offline demo — no API key, no account, no network required (run `pip install -r requirements.txt` first):

```bash
# ai-image-recolor-tool — 28 automated checks: color math, background detection, full HTTP API round-trip
python tests/test_all.py          # prefix with NO_BROWSER=1 on headless machines

# media-data-pipeline — sample feed -> real SQLite index + Markdown vault
python src/demo.py

# social-media-automation-agent — caption parsing -> classification -> image match -> publish plan
python src/demo.py
```

## 📫 Contact

- GitHub Issues: welcome for project inquiries
