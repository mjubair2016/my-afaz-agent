---
name: scrapling-wrapper
description: Wrapper for D4Vinci/Scrapling — adaptive web scraping for the modern web (HTTP requests, stealth browsers, JavaScript rendering, browser actions, API response capture, concurrent spiders, adaptive parsing). Use when asked to scrape, crawl, or extract data from websites; web_fetch fails; the site has anti-bot protections; or to write spiders. The Scrapling library itself is NOT installed here; this wrapper records how to use it.
metadata:
  source: https://github.com/D4Vinci/Scrapling
  docs: https://scrapling.readthedocs.io
  note: Wrapper skill only. No code from the repo is installed or executed.
---

# Scrapling (wrapper)

Scrapling is an adaptive web-scraping framework: one library from a single
request to a full-scale crawl. Its parser learns from website changes and
relocates elements automatically; its fetchers bypass anti-bot systems like
Cloudflare Turnstile; its spider framework scales to concurrent,
multi-session crawls with pause/resume and automatic proxy rotation.

## How to use

1. Install per-project as needed: `pip install scrapling` (Python 3;
   see https://scrapling.readthedocs.io for current requirements).
2. The upstream repo ships an official agent skill at
   `agent-skill/Scrapling-Skill/` (name: `scrapling-official`, also documented
   at https://scrapling.readthedocs.io/en/latest/ai/agent-skill.html).
   Fetch that skill on demand when a scraping task needs its full
   reference material and examples — it was not copied here.
3. Prefer the site's own API or plain HTTP fetch first; reach for Scrapling
   when rendering, stealth, or anti-bot handling is required.

## Source

Upstream: https://github.com/D4Vinci/Scrapling (MIT). Docs:
https://scrapling.readthedocs.io.
