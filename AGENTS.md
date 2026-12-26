# AGENTS.md: stateofcx2026

This repo contains blog posts about State of CX in 2026. Most work involves the `research/` folder.

## Key paths
- `research/` — markdown articles and supporting images
- `research/KDnuggets-Agentic-System-Design-Roadmap.md` — 7-step agentic system roadmap
- `research/julianfrank-blog.md` — blog post on "So what's going on outside the Core Contact Center"
- Images in `research/` are referenced relative to this folder; all have been downloaded locally so the markdown renders offline.

## Commands
- `codegraph_explore "<query>"` — explore code symbols (if code is added later)
- `firecrawl_scrape <url>` — scrape a page and save markdown + images to `research/`
- `firecrawl_scrape --formats markdown "url" -o .firecrawl/<name>.md` — fetch and store content

## Conventions
- Image paths in markdown are relative to `research/`. All images have been cached locally; do not rely on hotlinking.
- New blog articles should be added to `research/` with Markdown, and all referenced images downloaded in parallel using `curl -L -o <local-name> <url>`.
- After adding or editing markdown, verify that image links resolve relative to `research/` (not absolute URLs).
- `AGENTS.md`, `README.md`, and `.gitignore` at root are the only config files; no package.json, Makefile, or CI pipelines exist.

## What to avoid
- Do not assume images can be fetched at render time — they must be present in `research/` for offline use.
- Do not add new dependency or build configuration unless the repo evolves into a full project; this repo is currently content-only.
