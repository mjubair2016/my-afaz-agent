---
name: playwright-wrapper
description: Wrapper for microsoft/playwright — browser automation and end-to-end testing with Chromium, Firefox, and WebKit. Use when asked to automate a browser, run E2E tests, or drive a web app as an agent (Playwright Test, Playwright CLI, Playwright MCP, or the Playwright library). The Playwright repo itself is NOT installed here; this wrapper records how to use it per-project.
metadata:
  source: https://github.com/microsoft/playwright
  docs: https://playwright.dev
  note: Wrapper skill only. No code from the repo is installed or executed. The repo's own .claude/skills are contributor/dev tooling (release, cherry-pick, bisect, dep audits) and are deliberately NOT copied.
---

# Playwright (wrapper)

Playwright is a framework for web automation and testing. It drives Chromium,
Firefox, and WebKit with a single API — in tests, in scripts, and as a tool
for AI agents.

## Which route to use

| Need | Install / run |
|---|---|
| End-to-end testing | `npm init playwright@latest` (Playwright Test) |
| Coding agents (Claude Code, Copilot) | `npm i -g @playwright/cli@latest` (Playwright CLI) |
| AI agents / LLM-driven automation | `npx @playwright/mcp@latest` (Playwright MCP — see blueprint §7) |
| Browser automation scripts | `npm i playwright` (Playwright Library) |
| Test authoring in VS Code | Playwright VS Code extension |

## How to use

1. Install per-project (never globally into this workspace) using the route
   above that fits the task.
2. Prefer the MCP server (`@playwright/mcp`) for agent-driven browsing and
   the Test runner for repeatable E2E suites.
3. Docs: https://playwright.dev — API reference at
   https://playwright.dev/docs/api/class-playwright.

## Source

Upstream: https://github.com/microsoft/playwright (Apache 2.0). Fetch it on
demand if a newer version or its internal agent skills are needed. The
repo also ships agent skills for its own CLI/trace/component-testing tools
under `packages/playwright-core/src/tools/skills/` — consult them online if
a task needs them.
