---
name: ai-website-cloner-template-wrapper
description: Wrapper for JCodesMore/ai-website-cloner-template — clone any website with one command by recreating it as a clean Next.js app. Use when asked to clone, replicate, or reverse-engineer an existing website (including Framer sites and animated pages). The template repo itself is NOT installed here; this wrapper records how to set it up per-project.
metadata:
  source: https://github.com/JCodesMore/ai-website-cloner-template
  note: Wrapper skill only. No code from the repo is installed or executed.
---

# AI Website Cloner Template (wrapper)

Give an AI coding agent a URL and it recreates the website as a clean
Next.js app. Best results with Claude Code + Opus 5.5; also supports Codex,
Cursor, and OpenCode.

## How to use

1. Set up a standalone project from the template (ask the agent to clone
   https://github.com/JCodesMore/ai-website-cloner-template into a new
   folder, remove its origin remote, install dependencies, and run
   `npm run check`), or use it as a GitHub template repository.
2. Open the project in the agent with browser access enabled and ask it to
   clone the target URL. Recreated pages live under `src/app/`,
   `src/components/sites/<site>/`, `public/sites/<site>/`, with research in
   `docs/research/<site>/`.
3. Match the source before adding any new design direction. Deliver working,
   editable code: screenshots, iframes, and downloaded production bundles
   are references, not the implementation.
4. The upstream repo ships an agent skill at
   `.agents/skills/clone-website/` — fetch it on demand when a cloning task
   needs its full procedure; it was not copied here.

## Source

Upstream: https://github.com/JCodesMore/ai-website-cloner-template (MIT).
