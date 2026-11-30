# Cloudflare Skills Install Report — 2026-11-27

Owner: Jafrul (hasanjunait2023@gmail.com, GitHub hasanjunait2023)
Batch: Phase 2 Cloudflare — official Cloudflare skills (+24 folders)
Timezone: Asia/Dhaka (UTC+6)

## Source

- Repo: `https://github.com/cloudflare/skills.git`
- Verified first with `git ls-remote` — HEAD `ff191de7d903788eceaf516a514ae7d3b56b924a`
- Cloned shallow (`--depth 1`) to `/tmp/cf-skills` only; clone removed after copying.
- Skills live in the repo under `skills/` (24 folders, total 1.2 MB).

## Safety

- Inspected before copying. Copied ONLY folders containing a `SKILL.md`.
- Skipped: `.git`, `node_modules`, binaries, any file >2 MB (none found — 0 files >2 MB in the installed set, 0 `node_modules`/`.git` entries copied).
- NEVER executed install scripts, binaries, or code from the repo. No code was run.
- No secrets requested or stored.

## Installed (24)

| # | Skill folder |
|---|---|
| 1 | agents-sdk |
| 2 | artifacts |
| 3 | basin |
| 4 | cf-cli |
| 5 | cloudflare |
| 6 | cloudflare-app-bootstrap |
| 7 | cloudflare-email-service |
| 8 | cloudflare-one |
| 9 | cloudflare-one-migrations |
| 10 | durable-objects |
| 11 | flagship |
| 12 | frameworks-on-cloudflare |
| 13 | gateway-workers |
| 14 | k2 |
| 15 | nextjs-on-cloudflare |
| 16 | sandbox-migrate-to-next |
| 17 | sandbox-next |
| 18 | sandbox-stable |
| 19 | turnstile-spin |
| 20 | web-perf |
| 21 | workers-best-practices |
| 22 | workers-development |
| 23 | workers-profiling |
| 24 | wrangler |

## Skipped-existing (0)

`~/workspace/custom-skills/` was empty (0 folders) before this batch, so nothing was skipped. No folder was overwritten.

## Failures (0)

No repo or skill failed. No errors during `git ls-remote`, shallow clone, or copy.

## Discrepancy vs blueprint

The blueprint (§5.4 / Appendix A) lists `cloudflare-deploy` among the Cloudflare skills, but the current upstream `cloudflare/skills` repo contains no `cloudflare-deploy` folder. The repo's 24 SKILL.md folders are exactly the 24 installed above (including `cf-cli`, `sandbox-migrate-to-next`, `sandbox-next`, `sandbox-stable`, `web-perf`). `cloudflare-deploy` appears to have been renamed/removed upstream (likely superseded by `cf-cli`). Not installed — nothing to install from upstream.

## Verification

- Every installed folder verified to contain a `SKILL.md` after copying (0 missing).
- Final live `ls` count of `~/workspace/custom-skills/`: **24 skill folders** (25 entries total including this report file itself).
