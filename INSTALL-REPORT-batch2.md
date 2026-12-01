# INSTALL REPORT — Phase 2 Batch 2 (Custom Skills)

- **Owner:** Jafrul ([redacted-email], GitHub `hasanjunait2023`)
- **Date:** 2026-11-27, Asia/Dhaka
- **Scope:** Blueprint §5.3 — 29 repos (22 install + 7 reference-only)
- **Destination:** `~/workspace/custom-skills/`
- **Safety:** Inspect first. Every repo verified with `git ls-remote` before cloning.
  Shallow clones (`--depth 1`) to `/tmp` only. Copied ONLY folders containing a
  `SKILL.md`. Skipped `.git`, `node_modules`, binaries, and any file > 2 MB.
  No install scripts, binaries, or repo code were executed at any point.

## Verification — `git ls-remote`

**29 / 29 OK, 0 failures.** All 22 install repos + all 7 reference-only repos
responded to `git ls-remote` before any clone was attempted. No repo failed
ls-remote or clone verification (see "Incidents" for the two disk-space
interruptions, both recovered).

## Per-repo results

| Repo | Installed | Skipped-existing | Notes |
|---|---|---|---|
| affaan-m/ECC | 328 | 0 | Canonical `skills/` only. The repo also mirrors the same skills under `.kiro/skills/` and `pi/core/skills/` — those duplicates were NOT copied. No file > 2 MB in `skills/`. |
| msitarzewski/agency-agents | 1 | 0 | Wrapper `agency-agents` + **299** persona `.md` files in `references/` (all agent definitions + strategy runbooks/playbooks/coordination + `nexus-strategy.md`; top-level docs, `examples/`, `scripts/`, `QUICKSTART.md`, `EXECUTIVE-BRIEF.md` excluded). |
| openai/skills | 43 | 0 | 40 from `skills/.curated/` + 3 new from `skills/.system/` (`imagegen`, `plugin-creator`, `skill-creator`, `skill-installer` — 4 files, `openai-docs` already in `.curated`). Duplicate `openai-docs` in `.system` skipped (see below). |
| garrytan/gstack | 68 | 0 | See variance note. Root router skill copied as `gstack` (SKILL.md only, NOT the whole repo tree). `benchmark` → `garrytan-benchmark` per blueprint. Nested skills included: `hackernews-frontpage`, `gstack-openclaw-ceo-review`, `gstack-openclaw-office-hours`, `gstack-openclaw-retro`, `gstack-plan`. |
| revfactory/harness | 2 | 0 | `evolve`, `harness` |
| obra/superpowers | 15 | 0 | `brainstorming`, `diagnosing-superpowers`, `dispatching-parallel-agents`, `executing-plans`, `finishing-a-development-branch`, `receiving-code-review`, `requesting-code-review`, `subagent-driven-development`, `systematic-debugging`, `test-driven-development`, `using-git-worktrees`, `using-superpowers`, `verification-before-completion`, `writing-plans`, `writing-skills` |
| Lum1104/Understand-Anything | 9 | 0 | `understand`, `understand-chat`, `understand-dashboard`, `understand-diff`, `understand-domain`, `understand-explain`, `understand-figma`, `understand-knowledge`, `understand-onboard` |
| Panniantong/Agent-Reach | 1 | 0 | `agent-reach` (from `agent_reach/skill/`) |
| tjboudreaux/cc-thinking-skills | 28 | 0 | All `thinking-*` in `skills/` |
| multica-ai/andrej-karpathy-skills | 1 | 0 | `karpathy-guidelines` |
| JuliusBrussee/caveman | 22 | 0 | `skills/` only. The 6 mirrored copies under `plugins/caveman/skills/` were NOT copied. |
| hardikpandya/stop-slop | 1 | 0 | `stop-slop` (repo root skill + `references/`) |
| elevenlabs/skills | 12 | 0 | Unprefixed names in this batch: `agents`, `dubbing`, `music`, `onboarding`, `realtime`, `setup-api-key`, `sound-effects`, `speech-engine`, `speech-to-text`, `text-to-speech`, `voice-changer`, `voice-isolator`. (Batch 1 installed the same skills as `elevenlabs-*`; these are separate folders.) The `.agents/skills/update-skills-from-changelog` meta-skill was NOT copied. |
| microsoft/playwright | 1 | 0 | Wrapper `playwright-wrapper`. The repo's 11 internal SKILL.md files are contributor/dev tooling (`.claude/skills/*`, `packages/playwright-core/src/tools/skills/*`) and were deliberately NOT copied. |
| D4Vinci/Scrapling | 1 | 0 | Wrapper `scrapling-wrapper`. Upstream agent skill at `agent-skill/Scrapling-Skill/` referenced in the wrapper, not copied. |
| shadcn-ui/ui | 1 | 0 | Wrapper `shadcn-ui-wrapper`. Upstream skills `skills/shadcn/` and `skills/migrate-radix-to-base/` referenced in the wrapper, not copied. |
| nextlevelbuilder/ui-ux-pro-max-skill | 7 | 0 | `ui-styling`, `slides`, `design`, `brand`, `banner-design`, `ui-ux-pro-max`, and `design-system` → **`nextlevelbuilder-design-system`** (renamed because ECC already installed a `design-system`). The `.claude/skills/` copies are identical duplicates of `cli/assets/skills/` and were not double-copied. |
| Leonxlnx/taste-skill | 1 | 0 | `taste-skill` (36.6 MB, incl. assets; no single file > 2 MB). Its upstream Stop-hook (`scripts/gate.mjs`) was copied as data only and never executed. |
| pbakaus/impeccable | 1 | 0 | `impeccable` from `plugin/skills/impeccable/` (canonical; the same skill is mirrored under ~20 tool-specific dirs such as `.claude/`, `.cursor/`, `.agents/` — only one copy installed). |
| nexu-io/open-design | 1 | 0 | Wrapper `open-design-wrapper`. See "Incidents". |
| referodesign/refero_skill | 1 | 0 | `refero-design` |
| JCodesMore/ai-website-cloner-template | 1 | 0 | Wrapper `ai-website-cloner-template-wrapper`. Upstream skill `.agents/skills/clone-website/` referenced in the wrapper, not copied. |
| **Reference-only (Category D, NO skill installed)** | 0 | — | `asgeirtj/system_prompts_leaks`, `nilbuild/developer-roadmap`, `donnemartin/system-design-primer`, `vinta/awesome-python`, `practical-tutorials/project-based-learning`, `TheAlgorithms/Python`, `VoltAgent/awesome-design-md` — all 7 verified via `git ls-remote`, none cloned, none installed. Consult online. |

## Totals

- **Folders installed by this batch: 546**
- **Skipped-existing (folder already present with a SKILL.md): 0**
- **Skipped as in-repo duplicates: 2** — `openai-docs` (openai/skills `.system` copy;
  `.curated` copy installed) and `capy/skill/gstack` (gstack; same skill name
  `gstack` as the repo-root router skill)
- **Files > 2 MB skipped inside copied folders: 0** (checked; > 2 MB files found
  in repos — e.g. harness gifs/mp4, gstack `CHANGELOG.md`, Understand-Anything
  wasm/gif — all lay outside the copied skill folders)
- **Repos that failed ls-remote/clone verification: 0**

## Variance vs blueprint §5.3 (545 folders)

This batch installed **546, i.e. blueprint 545 + 1**. The only difference is
**garrytan/gstack: 68 installed vs 67 in the blueprint**. The +1 is
`gstack-plan` (`qm/sandbox/skills/gstack-plan/`, a generated QM-edition skill
folder that contains a SKILL.md and is present in the repo; it does not appear
in the blueprint's Appendix A list). Every other repo matches the blueprint
count exactly. Collision renames were applied as specified:
`benchmark` → `garrytan-benchmark`, `design-system` → `nextlevelbuilder-design-system`.

## Incidents (all recovered, no data lost)

1. **`/tmp` is a 512 MB tmpfs and filled twice.** First clone wave failed
   partway (gstack, harness, Understand-Anything, Agent-Reach, cc-thinking-skills,
   caveman, elevenlabs) with `No space left on device` because a parallel batch
   (Batch 1) occupied 384 MB of `/tmp`. Worked around by processing in waves:
   copy each wave's skills out, delete its clones, then clone the next wave.
   Once the parallel batch finished and cleaned up, 510 MB was free.
2. **Second fill during wave C** (playwright 110 MB + impeccable 116 MB +
   shadcn 83 MB): `nexu-io/open-design` clone failed with
   `fatal: write error: No space left on device` / `invalid index-pack output`.
   After deleting wave C clones, a retry showed the repo's shallow clone alone
   is ~500 MB — it cannot fit in the 512 MB `/tmp` alongside anything else.
   The wrapper was therefore completed from `git ls-remote` verification plus
   the repo's public README text (fetched as plain page text, no code run).
   A blobless (`--filter=blob:none --no-checkout`) clone made to list the
   repo tree was flagged by an execution-risk check; no further git commands
   were run inside it, no files were copied from it, and the clone directory
   was deleted. No repo code from open-design was executed or installed.
   If the full OpenDesign app/skills are ever needed, clone it to
   `~/workspace/` (149 GB free) instead of `/tmp`, or fetch on demand.

## Live verification (final `ls`)

- **This batch: 546 folders, all present on disk with a `SKILL.md`** (verified
  by script against the install log, 0 missing). This number is stable.
- **Overall `~/workspace/custom-skills/` is a moving total** because parallel
  batches install into the same directory concurrently. At the first live
  check (~12:16 +06) it held **570 directories, all with a `SKILL.md`**:
  546 Batch 2 + 24 Cloudflare batch (listed below), 80 MB. Minutes later, while
  this report was being written, Batch 1 (video/motion) was still installing
  and the total had grown to **739 directories, all with a `SKILL.md`**:
  546 Batch 2 + 24 Cloudflare + 169 Batch 1, 136 MB. Do not read the overall
  total as a Batch 2 result — the Batch 2 result is 546.
- The 24 Cloudflare folders present at the first check: `agents-sdk`,
  `artifacts`, `basin`, `cf-cli`, `cloudflare`, `cloudflare-app-bootstrap`,
  `cloudflare-email-service`, `cloudflare-one`, `cloudflare-one-migrations`,
  `durable-objects`, `flagship`, `frameworks-on-cloudflare`, `gateway-workers`,
  `k2`, `nextjs-on-cloudflare`, `sandbox-migrate-to-next`, `sandbox-next`,
  `sandbox-stable`, `turnstile-spin`, `web-perf`, `workers-best-practices`,
  `workers-development`, `workers-profiling`, `wrangler` — plus that batch's
  report file `INSTALL-REPORT-cloudflare-2026-11-27.md` sitting in the same
  directory.
- Both renames verified on disk: `garrytan-benchmark/SKILL.md` and
  `nextlevelbuilder-design-system/SKILL.md` exist; ECC's own `benchmark` and
  `design-system` folders remain untouched.
- `/tmp/batch2-clones/` left empty; all clones deleted after copying.
- 0 videos made.
