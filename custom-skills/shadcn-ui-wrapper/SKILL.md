---
name: shadcn-ui-wrapper
description: Wrapper for shadcn-ui/ui — beautifully designed, customizable components you add as source code to your own project (shadcn/ui). Use when building a component library, adding/searching/fixing/styling shadcn components, working with a components.json project, or applying a DESIGN.md / brand spec to shadcn/ui. The component library itself is NOT installed here; this wrapper records how to use it per-project.
metadata:
  source: https://github.com/shadcn-ui/ui
  docs: https://ui.shadcn.com/docs
  note: Wrapper skill only. No code from the repo is installed or executed.
---

# shadcn/ui (wrapper)

shadcn/ui is a set of components you customize, extend, and build on — the
components are added as source code to the user's project via the CLI, not as
a dependency.

## How to use

1. In the target project, run the CLI with the project's package runner:
   `npx shadcn@latest`, `pnpm dlx shadcn@latest`, or
   `bunx --bun shadcn@latest` (match the project's `packageManager`).
2. Useful commands: `npx shadcn@latest init`,
   `npx shadcn@latest add <component>`, `npx shadcn@latest info --json`,
   `npx shadcn@latest docs <component>`.
3. The upstream repo ships an agent skill at `skills/shadcn/` (plus
   `skills/migrate-radix-to-base/` for Radix → Base UI migration). Fetch
   those on demand when a task needs their full component docs and examples
   — they were not copied here.

## Source

Upstream: https://github.com/shadcn-ui/ui (MIT). Docs:
https://ui.shadcn.com/docs.
