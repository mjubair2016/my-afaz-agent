---
name: remotion-framework
description: Reference pointer for the Remotion framework (React-based programmatic video). The framework repo is NOT installed as a skill; the installable Remotion skills are the remotion-* folders. Use this wrapper to know when to reach for Remotion itself.
---

# Remotion Framework — Reference

- Source repo: `remotion-dev/remotion` (verified to exist; **not cloned** — the framework is a per-project npm dependency, not a skill).
- The installable Remotion skills are the 14 `remotion-*` folders (best-practices, captions, create, docs, elements, interactivity, license, maps, markup, multimedia, render, saas, studio, upgrade) from `remotion-dev/skills`.
- Docs: remotion.dev.

## When to use Remotion

- Programmatic, code-driven video: data-driven explainers, captioned reels, maps, charts, SaaS product videos.
- Render deterministically frame-by-frame; drive animation with `useCurrentFrame()`, `interpolate()`, and `spring()` — not `requestAnimationFrame`.
- Related: `hyperframes` / `hyperframes-cli` (HyperFrames composition), `openmontage-remotion`, `openmontage-remotion-best-practices`, `openmontage-remotion-to-hyperframes`.

## Rules

- Install Remotion per project (`npm`) when building a video project — never as part of a skill install, and never run untrusted repo code.
- Verify renders against the owner's reference video (frame screenshots), per the standing video rule.
