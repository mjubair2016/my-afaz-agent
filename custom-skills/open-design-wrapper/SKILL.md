---
name: open-design-wrapper
description: Wrapper for nexu-io/open-design — the 1st collaborative AI design agent workspace (local-first, open source). Use when asked to create motion, prototypes, websites, apps, dashboards, presentations, images, or videos with a team and AI agents, or to work with OpenDesign skills, design templates, design systems, or plugins. The OpenDesign app itself is NOT installed here; this wrapper records how to use it.
metadata:
  source: https://github.com/nexu-io/open-design
  docs: https://open-design.ai
  note: Wrapper skill only. No code from the repo is installed or executed. The full repo clone was not feasible in this workspace (shallow clone exceeds the 512 MB /tmp volume); this wrapper is based on the repo's public README only.
---

# OpenDesign (wrapper)

OpenDesign is the 1st collaborative AI design agent workspace — local-first
and open source (Apache 2.0). Start with a brief, then use your coding agent
or OpenDesign Cloud to create a prototype that follows your design system.
Share it with your team for feedback, and let your agent refine it in the
same project. It creates motion, prototypes, websites, apps, dashboards,
presentations, images, and videos.

## What it offers

- **Studio** — build and refine interactive web prototypes, slides/decks,
  images, and HyperFrames motion graphics with an agent and live preview.
- **Design Systems** — inspect brand assets and refine them with an agent.
- **Plugins** — skills and design templates that can be inspected and
  adapted; the repo also ships an `od-contribute` skill for contributing
  skills, design systems, docs, and translations.
- **Skills and design templates** — reusable skills, 15 deck templates,
  36 themes, prompt templates, and design-system packs.

## How to use

1. **Desktop app (recommended, zero config)** — download from
   https://open-design.ai. Or run from source / Docker / Sealos per the
   repo's Quick Start.
2. **From a coding agent (no UI)** — connect OpenDesign to the agent with
   MCP: `od mcp install <agent>` (Claude Code, Codex, Cursor, OpenCode,
   OpenClaw, Copilot, Kiro, Trae, Hermes, and more; DeepSeek Harness is a
   native runtime via the `dsh` CLI). Dry-run with `--print` first.
3. **BYOK proxy** — `POST /api/proxy/{anthropic,openai,azure,google,ollama,
   senseaudio}/stream` with your own key when no CLI is installed.

## Source

Upstream: https://github.com/nexu-io/open-design (Apache 2.0). Fetch it on
demand if the full app, its skills (`skills/`), or design templates are
needed — none of them are installed here.
