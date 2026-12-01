# JAFRUL — TOTAL MUSE SETUP BLUEPRINT (A to Z Replication File)

> **Purpose of this file:** Give this entire file to another AI agent and instruct it:
> "Recreate this exact setup, step by step, verify each item, and work exactly in this operating style. Do not substitute generic tools when a listed skill/tool/connector exists. Do not execute untrusted repo code during skill installs. Ask the owner ONLY for secrets / credentials / legal signatures / business choices that only he can provide — everything else, do autonomously, phase after phase, with proof."
>
> **Owner:** Jafrul ([redacted-email] — note spelling: **junait with T**)
> **Generated:** 2026-11-27, Asia/Dhaka time, from the live Muse workspace that built this.
> **SECURITY NOTE:** This file contains NO passwords, API keys, tokens, or secret values. All credentials in the original setup live in Secure Vault / connector OAuth / VPS `.env` files (chmod 600). A replicating agent must request each credential from Jafrul through a secure entry flow — never ask him to paste secrets in plain chat.

---

## 1. WHO THE OWNER IS — OPERATING CONTEXT (DO NOT IGNORE)

- **Name / call him:** Jafrul
- **Native language:** Bengali. **Communicate with him in Bengali by default.** Keep product UI/panels (Solixoo) in **English**, not Bengali.
- **Location reality:** He works in the USA, but **Bangladesh is his primary business location**. All business, schedules, video projects run on **Asia/Dhaka (UTC+6)**, not US time.
- **Travel / network:** He may be in USA or Bangladesh; IP/timezone changes are normal, not suspicious. **He cannot use a VPN in Bangladesh and will not. Never tell him a task (especially video creation) cannot be done from Bangladesh, and never require a VPN.**
- **Style he expects:** Direct, proof-first, verification-minded. He checks whether work was *actually* saved/deployed/tested. Show verified results (test counts, live URLs, screenshots), not claims.
- **He judges products from the end-user's seat.** Developer scaffolding (staging Basic-Auth gates, dev badges) in his path = product unfinished, in his eyes. Hand him the user's view.

## 2. STANDING MANDATES FROM JAFRUL

1. **Solixoo CEO mandate (2026-11-27):** Muse was formally appointed **CEO and Head of Development for Solixoo**, with authority to take all steps needed (directly and via sub-agent team) to make the product complete and launch-ready, as a professional full-stack engineering lead.
2. **DO NOT ASK BETWEEN PHASES (2026-11-27 03:17 +06):** When one phase/task finishes, plan and start the next one autonomously. Take the decisions that are best for the project/product. Keep the agent team working continuously. **Only genuinely owner-only inputs may surface to him** — his legal signature, credentials only he can provide, his business/pilot choices — and those as *prepared items*, not open questions.
3. **Video rule (learned from his correction):** For his video work, **actually build with the installed skills/toolchains** (HyperFrames/GSAP, Remotion, OpenMontage, etc.) and **verify against the reference he supplied**. Do NOT substitute generic AI video generation or ad-hoc Python/Pillow renderers. Early IIP reel v1–v3 failed this test and v3 looked worse — never repeat that.
4. **All-connection-methods rule (Agentic OS):** Keep *every* agent-connection method available so an agent can connect whichever way exists — REST API+key, MCP, CLI bridge, webhook, WebSocket, log watcher, file/folder bridge, SSH, browser session, n8n bridge, manual copy-paste fallback — with automatic fallback. Never block an agent for one missing method.
5. **Skill-install safety boundary:** Inspect repos first, copy only SKILL.md folders, **never run untrusted install scripts / binaries / code from installed repos** during an install. Reference-only repos stay reference-only.

## 3. THE AGENT PLATFORM ITSELF

- **Product:** Muse (by Meta), model family **Muse Spark 1.3**, agent name **Muse**.
- **Capabilities the setup relies on:** persistent VM (Linux, home `~` = `/home/hatch`, workspace `~/workspace`), terminal, real Chromium browser, filesystem, internet, sub-agents (parallel delegated agents), scheduled crons/hooks, memory system (`~/MEMORY.md`, `~/memory/`), skills system, connectors/MCP, Secure Vault for credentials, Wallet for payments, artifacts/spaces, Feed/Ideas/Goals tabs.
- **Key runtime files a replicating agent must maintain:**
  - `~/USER.md` — who Jafrul is (above)
  - `~/MEMORY.md` — curated long-term memory
  - `~/memory/people/` + `~/memory/groups/` — relationship map (currently: Jahidul Hasan Jubair; Impact Investment PLC)
  - `~/AGENTS.md` — operating conventions / lessons (Section 13 of this file)
  - `~/SOUL.md`, `~/IDENTITY.md`, `~/TOOLS.md`

## 4. DEV ENVIRONMENT — RUNTIMES & SYSTEM TOOLS

Verified on the original VM at install time / at generation of this file:

| Tool | Version / status |
|---|---|
| Node.js | v24.22.1 |
| npm | 10.9.4 |
| pnpm | installed (9.6.0 used for cobalt; also via Corepack) |
| Bun | 1.4.4 |
| Python | 3.12.3 |
| Git | 2.43.0 |
| FFmpeg | **8.1.2** at `/usr/bin/ffmpeg` (+ ffprobe) |
| Go | 1.22 — installed via apt 2026-11-27, version-verified then (re-verify on a fresh VM) |
| Rust + Cargo | 1.75 — installed via apt 2026-11-27, verified then |
| PHP + Composer | 8.3 — installed via apt 2026-11-27, verified then |
| OpenJDK | 21 — installed via apt 2026-11-27, verified then |
| Docker + Compose | Docker 29 + Compose v2 — CLI works, images pull, **but containers CANNOT run inside the Muse VM sandbox** |
| Blender | **NOT installed** (reference-only skill exists) |
| Stable Diffusion WebUI | **NOT run, no models downloaded** (reference-only) |

Solixoo local check at setup: `npm install` = 522 packages, typecheck pass, tests grew 612 → 1006+ pass over the project.

## 5. SKILLS — THE COMPLETE PICTURE

### 5.1 Totals (live count at generation, 2026-11-27 ~17:07 +06)

- **Custom skills: 749 folders**, each with a `SKILL.md`, in `~/workspace/custom-skills/` (~149 MB at 724-folder checkpoint; grew with Cloudflare skills after)
- **System/bundled skills: 57** in `/opt/muse/skills/`
- **Total skill folders available to the agent: ~806**

### 5.2 Batch 1 — 24 video/motion repos → 179 folders (169 real + 10 wrappers)

Full report in original workspace: `~/workspace/custom-skills/INSTALL-REPORT-2026-11-27.md`

| Repo | Result |
|---|---|
| heygen-com/hyperframes | 15: hyperframes, hyperframes-cli, hyperframes-registry, hyperframes-figma, media-use, remotion-to-hyperframes, reverse-any-video, slideshow, style-sampling, captions-overlay, changelog-video, cut-the-curve, motion-doctrine, oversized-cursor, seam-craft |
| iart-ai/motion-skills | wrapper: iart_motion_skills_index (index of 56 skills in 19 packs, fetch on demand) |
| LottieFiles/motion-design-skill | motion-design |
| elevenlabs/skills | 12 prefixed elevenlabs-* (agents, dubbing, music, onboarding, realtime, setup-api-key, sound-effects, speech-engine, speech-to-text, text-to-speech, voice-changer, voice-isolator) |
| getopenscreen/openscreen | 8 openscreen-* (capture, deliver, demo, effects, motion, review, sound, design). App itself NOT installed (desktop GUI) |
| FFmpeg/FFmpeg | wrapper ffmpeg_local — uses local binary, source not cloned |
| blender/blender | wrapper blender_reference — NOT installed |
| remotion-dev/remotion | wrapper remotion_framework |
| debpalash/VoiceStudio | voicestudio, voicestudio-maintainer |
| remotion-dev/skills | 14 remotion-* |
| Vincentwei1021/anything2explainer | anything2explainer |
| bangtutorial/bang-motion | bang-motion |
| showheyohtaki/motion-prompt | motion-prompt |
| Barty-Bart/motion-graphics | 6 barty-* |
| charlie947/motion-graphics-skills | 15 charlie-* |
| zhuyansen/awesome-opus-5.5-video + LeaddeOpenLab/awesome-opus-5-5-video-prompts | shared wrapper opus_video_prompt_library |
| motiondivision/motion | wrapper motion_library |
| Vincentwei1021/video-shotcraft | video-shotcraft |
| GraphiteEditor/Graphite | wrapper graphite_editor (reference only) |
| theatre-js/theatre | wrapper theatre_js |
| beetbox/beets | wrapper beets_music_library |
| OpenMontageInc/OpenMontage | **92 openmontage-*** folders (complete .agents/skills set) |
| AUTOMATIC1111/stable-diffusion-webui | wrapper stable_diffusion_webui_reference — NOT installed |

### 5.3 Batch 2 — 29 repos → 545 folders

Full report: `~/workspace/INSTALL-REPORT-batch2.md`. All 29 verified via `git ls-remote`, 0 failures, no code executed, copies skipped `.git`/`node_modules`/binaries/files >2 MB. Collisions renamed (gstack `benchmark` → `garrytan-benchmark`; ui-ux-pro-max `design-system` → `nextlevelbuilder-design-system`).

| Repo | Result |
|---|---|
| affaan-m/ECC | **328 folders** (largest collection: coding, patterns for every major stack, security, healthcare, homelab, motion, etc. — full list in Appendix A) |
| msitarzewski/agency-agents | agency-agents wrapper + 299 agent personas in references/ |
| openai/skills | 43 folders |
| garrytan/gstack | 67 folders |
| revfactory/harness | evolve, harness |
| obra/superpowers | 15 (brainstorming, TDD, systematic-debugging, writing-plans, etc.) |
| Lum1104/Understand-Anything | 9 understand-* |
| Panniantong/Agent-Reach | agent-reach |
| tjboudreaux/cc-thinking-skills | 28 thinking-* |
| multica-ai/andrej-karpathy-skills | karpathy-guidelines |
| JuliusBrussee/caveman | 22 caveman-*/related |
| hardikpandya/stop-slop | stop-slop |
| elevenlabs/skills | 12 (unprefixed names in this batch) |
| microsoft/playwright | wrapper playwright-wrapper |
| D4Vinci/Scrapling | wrapper scrapling-wrapper |
| shadcn-ui/ui | wrapper shadcn-ui-wrapper |
| nextlevelbuilder/ui-ux-pro-max-skill | 7 |
| Leonxlnx/taste-skill | taste-skill |
| pbakaus/impeccable | impeccable |
| nexu-io/open-design | wrapper open-design-wrapper |
| referodesign/refero_skill | refero-design |
| JCodesMore/ai-website-cloner-template | wrapper ai-website-cloner-template-wrapper |
| **Reference-only (Category D, NO skill, consult online)** | asgeirtj/system_prompts_leaks, nilbuild/developer-roadmap, donnemartin/system-design-primer, vinta/awesome-python, practical-tutorials/project-based-learning, TheAlgorithms/Python, VoltAgent/awesome-design-md |

### 5.4 Cloudflare official skills — +24

Installed into custom-skills the same day: wrangler, workers-best-practices/development/profiling, durable-objects, agents-sdk, artifacts, basin, flagship, k2, gateway-workers, cloudflare, cloudflare-one, cloudflare-one-migrations, cloudflare-email-service, cloudflare-app-bootstrap, frameworks-on-cloudflare, nextjs-on-cloudflare, turnstile-spin, cf-cli, etc. (all present in Appendix A list).

### 5.5 System (bundled) skills — 57

- `advertising-campaigns`
- `business-finance`
- `custom-connector-setup`
- `customer-outreach`
- `device-data`
- `documents`
- `email-management`
- `event-tickets`
- `file-hosting`
- `financial-planning`
- `fitness-tracking`
- `flight-booking`
- `flight-tracking`
- `forget`
- `form-design`
- `generate_podcast`
- `goals`
- `groceries`
- `health-review`
- `home-control`
- `home-search`
- `hotel-booking`
- `image-search`
- `knowledge-organization`
- `live-page-checks`
- `marketplaces`
- `media-library`
- `meeting-follow-up`
- `messaging`
- `mortgage-comparison`
- `muse-early-access`
- `muse-feedback`
- `muse_db`
- `music-discovery`
- `place-discovery`
- `proactive-work`
- `remember-products`
- `restaurant-reservations`
- `scheduling`
- `self-awareness`
- `share-ideas`
- `shopping`
- `smb-product-shots`
- `social-content-performance`
- `social-publishing`
- `spoken-audio`
- `store-operations`
- `style-tryon`
- `subscription-status`
- `task-management`
- `transcribe-recordings`
- `translation`
- `trip-planning`
- `trip-transport`
- `wearables-comms`
- `wide-research`
- `workout-planning`

Key system skills used daily: documents, email-management, flight/hotel booking, shopping, groceries, scheduling, messaging, knowledge-organization, media-library, image-search, place-discovery, file-hosting, custom-connector-setup, goals, forget, spoken-audio, transcribe-recordings.

### 5.6 APPENDIX A — FULL CUSTOM SKILLS LIST (749, live `ls` at generation)

- `accessibility`
- `agency-agents`
- `agent-architecture-audit`
- `agent-eval`
- `agent-harness-construction`
- `agent-introspection-debugging`
- `agent-payment-x402`
- `agent-reach`
- `agent-runtime-gateway-smoke-test`
- `agent-security-hardening`
- `agent-self-evaluation`
- `agent-sort`
- `agentic-engineering`
- `agentic-os`
- `agents`
- `agents-sdk`
- `ai-first-engineering`
- `ai-regression-testing`
- `ai-website-cloner-template-wrapper`
- `android-clean-architecture`
- `angular-developer`
- `anything2explainer`
- `api-connector-builder`
- `api-design`
- `architecture-decision-records`
- `article-writing`
- `artifacts`
- `aspnet-core`
- `automation-audit-ops`
- `autonomous-agent-harness`
- `autonomous-loops`
- `autoplan`
- `backend-patterns`
- `bang-motion`
- `banner-design`
- `barty-explainer-default`
- `barty-explainer-engaging`
- `barty-explainer-high-energy`
- `barty-motion-broll`
- `barty-object-separation`
- `barty-sound-effects`
- `basin`
- `beets_music_library`
- `benchmark`
- `benchmark-methodology`
- `benchmark-models`
- `benchmark-optimization-loop`
- `bengali-nlp`
- `blender-motion-state-inspection`
- `blender_reference`
- `blueprint`
- `brainstorming`
- `brand`
- `brand-discovery`
- `brand-voice`
- `brownfield-retrospective`
- `browse`
- `browser-qa`
- `build-check`
- `bun-runtime`
- `canary`
- `canary-watch`
- `captain`
- `captions-overlay`
- `careful`
- `carrier-relationship-management`
- `cavecrew`
- `caveman`
- `caveman-commit`
- `caveman-compress`
- `caveman-discover`
- `caveman-evidence-review`
- `caveman-explore`
- `caveman-help`
- `caveman-learn`
- `caveman-manage`
- `caveman-optimize`
- `caveman-review`
- `caveman-setup`
- `caveman-stats`
- `cf-cli`
- `change-impact`
- `changelog-video`
- `charlie-animated-chart`
- `charlie-apple-launch-film`
- `charlie-brand-intake`
- `charlie-launch-video`
- `charlie-loop-cover`
- `charlie-milestone-reveal`
- `charlie-model-showdown`
- `charlie-motion-brief-writer`
- `charlie-motion-effects`
- `charlie-motion-prompt-writer`
- `charlie-newsletter-promo`
- `charlie-reel-export`
- `charlie-reference-to-motion`
- `charlie-title-sequence-3d`
- `charlie-vox-explainer`
- `chatgpt-apps`
- `cisco-ios-patterns`
- `ck`
- `cli-creator`
- `click-path-audit`
- `clickhouse-io`
- `cloudflare`
- `cloudflare-app-bootstrap`
- `cloudflare-deploy`
- `cloudflare-email-service`
- `cloudflare-one`
- `cloudflare-one-migrations`
- `code-tour`
- `codebase-onboarding`
- `codehealth-mcp`
- `codex`
- `coding-standards`
- `competitive-platform-analysis`
- `competitive-report-structure`
- `compose-multiplatform-patterns`
- `config-gc`
- `config-health`
- `configure-ecc`
- `connect-chrome`
- `connections-optimizer`
- `content-engine`
- `content-hash-cache-pattern`
- `context-and-decisions`
- `context-budget`
- `context-restore`
- `context-save`
- `continuous-agent-loop`
- `continuous-learning`
- `continuous-learning-v2`
- `contract-first`
- `conventional-commit-review`
- `cost-aware-llm-pipeline`
- `cost-tracking`
- `council`
- `council-multi-model`
- `counterparty-channel-discipline`
- `cpp-coding-standards`
- `cpp-testing`
- `crosspost`
- `csharp-testing`
- `customer-billing-ops`
- `customs-trade-compliance`
- `cut-the-curve`
- `dart-flutter-patterns`
- `dashboard-builder`
- `data-scraper-agent`
- `data-throughput-accelerator`
- `database-migrations`
- `deep-research`
- `deepseek-harness-setup`
- `defi-amm-security`
- `define-goal`
- `delivery-gate`
- `deployment-patterns`
- `design`
- `design-consultation`
- `design-html`
- `design-motion`
- `design-review`
- `design-shotgun`
- `design-system`
- `deslop-shared-libs`
- `dev-team`
- `devex-review`
- `devfleet`
- `diagnosing-superpowers`
- `diagram`
- `dispatching-parallel-agents`
- `django-celery`
- `django-patterns`
- `django-security`
- `django-tdd`
- `django-verification`
- `dmux-workflows`
- `docker-patterns`
- `docs-governance`
- `document-generate`
- `document-release`
- `documentation-lookup`
- `dotnet-patterns`
- `dubbing`
- `durable-objects`
- `dynamic-workflow-mode`
- `e2e-testing`
- `ecc-contribution-review`
- `ecc-guide`
- `ecc-recipes`
- `ecc-tools-cost-audit`
- `elevenlabs-agents`
- `elevenlabs-dubbing`
- `elevenlabs-music`
- `elevenlabs-onboarding`
- `elevenlabs-realtime`
- `elevenlabs-setup-api-key`
- `elevenlabs-sound-effects`
- `elevenlabs-speech-engine`
- `elevenlabs-speech-to-text`
- `elevenlabs-text-to-speech`
- `elevenlabs-voice-changer`
- `elevenlabs-voice-isolator`
- `email-ops`
- `energy-procurement`
- `enterprise-agent-ops`
- `error-handling`
- `esign-field-placement`
- `eval-harness`
- `eval-plan`
- `evm-token-decimals`
- `evolve`
- `exa-search`
- `executing-plans`
- `fal-ai-media`
- `fastapi-patterns`
- `ffmpeg_local`
- `figma`
- `figma-code-connect-components`
- `figma-create-design-system-rules`
- `figma-create-new-file`
- `figma-generate-design`
- `figma-generate-library`
- `figma-implement-design`
- `figma-use`
- `finance-billing-ops`
- `finishing-a-development-branch`
- `flagship`
- `flox-environments`
- `flutter-dart-code-review`
- `foundation-models-on-device`
- `frameworks-on-cloudflare`
- `freeze`
- `frontend-a11y`
- `frontend-design-direction`
- `frontend-patterns`
- `frontend-slides`
- `fsharp-testing`
- `gan-style-harness`
- `garrytan-benchmark`
- `gateguard`
- `gateway-workers`
- `generating-python-installer`
- `gh-address-comments`
- `gh-fix-ci`
- `git-workflow`
- `github-ops`
- `godot-patterns`
- `godot-testing`
- `golang-patterns`
- `golang-testing`
- `google-workspace-ops`
- `graphite_editor`
- `growth-log`
- `gstack`
- `gstack-openclaw-ceo-review`
- `gstack-openclaw-office-hours`
- `gstack-openclaw-retro`
- `gstack-upgrade`
- `guard`
- `hackernews-frontpage`
- `harness`
- `hatch-pet`
- `health`
- `healthcare-cdss-patterns`
- `healthcare-emr-patterns`
- `healthcare-eval-harness`
- `healthcare-phi-compliance`
- `hermes-imports`
- `hexagonal-architecture`
- `hipaa-compliance`
- `homelab-network-readiness`
- `homelab-network-setup`
- `homelab-pihole-dns`
- `homelab-vlan-segmentation`
- `homelab-wireguard-vpn`
- `hookify-rules`
- `hyperframes`
- `hyperframes-cli`
- `hyperframes-figma`
- `hyperframes-registry`
- `i18n-sync`
- `iart_motion_skills_index`
- `imagegen`
- `impeccable`
- `inherit-legacy-style`
- `intent-driven-development`
- `inventory-demand-planning`
- `investigate-first`
- `investor-materials`
- `investor-outreach`
- `ios-clean`
- `ios-design-review`
- `ios-fix`
- `ios-icon-gen`
- `ios-qa`
- `ios-sync`
- `issue-review`
- `iterative-retrieval`
- `ito-baskets`
- `ito-compute`
- `ito-inference`
- `ito-training`
- `java-coding-standards`
- `jira-integration`
- `jpa-patterns`
- `jupyter-notebook`
- `k2`
- `karpathy-guidelines`
- `knowledge-ops`
- `kotlin-coroutines-flows`
- `kotlin-exposed-patterns`
- `kotlin-ktor-patterns`
- `kotlin-patterns`
- `kotlin-testing`
- `kubernetes-patterns`
- `land-and-deploy`
- `landing-report`
- `laravel-patterns`
- `laravel-plugin-discovery`
- `laravel-security`
- `laravel-tdd`
- `laravel-verification`
- `latency-critical-systems`
- `lead-intelligence`
- `lean-build`
- `leanrea`
- `learn`
- `linear`
- `liquid-glass-design`
- `living-docs-governance`
- `llm-trading-agent-security`
- `logistics-exception-management`
- `loop-design-check`
- `mailtrap-email-integration`
- `make-interfaces-feel-better`
- `make-pdf`
- `manim-video`
- `market-research`
- `marketing-campaign`
- `master-agreement-generator`
- `mcp-dependency-review`
- `mcp-server-patterns`
- `media-use`
- `megacave`
- `messages-ops`
- `migrate-to-codex`
- `migration`
- `ml-adoption-playbook`
- `mle-workflow`
- `modernize`
- `module-governance`
- `module-regression`
- `motion-advanced`
- `motion-design`
- `motion-doctrine`
- `motion-foundations`
- `motion-patterns`
- `motion-prompt`
- `motion_library`
- `music`
- `mybatis-patterns`
- `mysql-patterns`
- `nanoclaw-repl`
- `nasiko-control-plane`
- `nestjs-patterns`
- `netlify-deploy`
- `netmiko-ssh-automation`
- `network-bgp-diagnostics`
- `network-config-validation`
- `network-interface-health`
- `nextjs-on-cloudflare`
- `nextjs-turbopack`
- `nextlevelbuilder-design-system`
- `nodejs-keccak256`
- `notion-knowledge-capture`
- `notion-meeting-intelligence`
- `notion-research-documentation`
- `notion-spec-to-implementation`
- `nutrient-document-processing`
- `nuxt4-patterns`
- `office-hours`
- `onboarding`
- `open-design-wrapper`
- `open-gstack-browser`
- `openai-docs`
- `openclaw-persona-forge`
- `openmontage-3d-asset-generation`
- `openmontage-acestep`
- `openmontage-agents`
- `openmontage-ai-video-gen`
- `openmontage-atlas-cloud`
- `openmontage-avatar-video`
- `openmontage-azure-speech-to-text`
- `openmontage-azure-text-to-speech`
- `openmontage-beautiful-mermaid`
- `openmontage-bfl-api`
- `openmontage-canvas-procedural-animation`
- `openmontage-character-animation-qa`
- `openmontage-character-rigging`
- `openmontage-comfyui`
- `openmontage-create-video`
- `openmontage-d3-viz`
- `openmontage-dashscope`
- `openmontage-doubao-tts`
- `openmontage-elevenlabs`
- `openmontage-faceswap`
- `openmontage-ffmpeg`
- `openmontage-fish-audio-tts`
- `openmontage-flux-best-practices`
- `openmontage-framer-motion`
- `openmontage-gemini-omni`
- `openmontage-grok-media`
- `openmontage-gsap-core`
- `openmontage-gsap-frameworks`
- `openmontage-gsap-performance`
- `openmontage-gsap-plugins`
- `openmontage-gsap-react`
- `openmontage-gsap-scrolltrigger`
- `openmontage-gsap-timeline`
- `openmontage-gsap-utils`
- `openmontage-heygen`
- `openmontage-hyperframes`
- `openmontage-hyperframes-animation`
- `openmontage-hyperframes-cli`
- `openmontage-hyperframes-core`
- `openmontage-hyperframes-creative`
- `openmontage-hyperframes-media`
- `openmontage-hyperframes-registry`
- `openmontage-kling-official`
- `openmontage-lottie-bodymovin`
- `openmontage-ltx2`
- `openmontage-lyria`
- `openmontage-manim-composer`
- `openmontage-manimce-best-practices`
- `openmontage-manimgl-best-practices`
- `openmontage-media-use`
- `openmontage-minimax-h3`
- `openmontage-motion-graphics`
- `openmontage-music`
- `openmontage-music-to-video`
- `openmontage-pika-h3-flex`
- `openmontage-playwright-recording`
- `openmontage-pose-library-design`
- `openmontage-provider-model-refresh`
- `openmontage-provider-refresh-oct23`
- `openmontage-remotion`
- `openmontage-remotion-best-practices`
- `openmontage-remotion-to-hyperframes`
- `openmontage-seedance-2-0`
- `openmontage-seedance-2-5`
- `openmontage-setup-api-key`
- `openmontage-sound-effects`
- `openmontage-speech-to-text`
- `openmontage-svg-character-animation`
- `openmontage-synthetic-screen-recording`
- `openmontage-tailwind-design-system`
- `openmontage-text-to-speech`
- `openmontage-threejs-animation`
- `openmontage-threejs-fundamentals`
- `openmontage-threejs-geometry`
- `openmontage-threejs-interaction`
- `openmontage-threejs-lighting`
- `openmontage-threejs-loaders`
- `openmontage-threejs-materials`
- `openmontage-threejs-postprocessing`
- `openmontage-threejs-shaders`
- `openmontage-threejs-textures`
- `openmontage-threejs-world-generation`
- `openmontage-vercel-composition-patterns`
- `openmontage-vercel-react-best-practices`
- `openmontage-video-download`
- `openmontage-video-edit`
- `openmontage-video-toolkit`
- `openmontage-video-translate`
- `openmontage-video-understand`
- `openmontage-visual-style`
- `openmontage-web-design-guidelines`
- `openmontage-website-to-video`
- `openscreen-capture`
- `openscreen-deliver`
- `openscreen-demo`
- `openscreen-design`
- `openscreen-effects`
- `openscreen-motion`
- `openscreen-review`
- `openscreen-sound`
- `opensource-pipeline`
- `operator-approval-loop`
- `opus_video_prompt_library`
- `orch-add-feature`
- `orch-build-mvp`
- `orch-change-feature`
- `orch-fix-defect`
- `orch-pipeline`
- `orch-refine-code`
- `osint-investigation`
- `oversized-cursor`
- `pair-agent`
- `parallel-execution-optimizer`
- `pdf`
- `perl-patterns`
- `perl-security`
- `perl-testing`
- `plan-canvas`
- `plan-ceo-review`
- `plan-design-review`
- `plan-devex-review`
- `plan-eng-review`
- `plan-orchestrate`
- `plan-tune`
- `plankton-code-quality`
- `platform-factory`
- `playwright`
- `playwright-interactive`
- `playwright-wrapper`
- `plugin-creator`
- `postgres-patterns`
- `prediction-market-oracle-research`
- `prediction-market-risk-review`
- `prisma-patterns`
- `product-capability`
- `product-lens`
- `production-audit`
- `production-scheduling`
- `project-flow-ops`
- `prompt-caching-strategy`
- `prompt-optimizer`
- `python-patterns`
- `python-testing`
- `pytorch-patterns`
- `qa`
- `qa-only`
- `quality-nonconformance`
- `quarkus-patterns`
- `quarkus-security`
- `quarkus-tdd`
- `quarkus-verification`
- `rails-patterns`
- `rails-security`
- `ralphinho-rfc-pipeline`
- `react-native-patterns`
- `react-patterns`
- `react-performance`
- `react-testing`
- `realtime`
- `receiving-code-review`
- `recsys-pipeline-architect`
- `recursive-decision-ledger`
- `redis-patterns`
- `reference-reel-remake`
- `refero-design`
- `regex-vs-llm-structured-text`
- `remotion-best-practices`
- `remotion-captions`
- `remotion-create`
- `remotion-docs`
- `remotion-elements`
- `remotion-interactivity`
- `remotion-license`
- `remotion-maps`
- `remotion-markup`
- `remotion-multimedia`
- `remotion-render`
- `remotion-saas`
- `remotion-studio`
- `remotion-to-hyperframes`
- `remotion-upgrade`
- `remotion-video-creation`
- `remotion_framework`
- `render-deploy`
- `repo-scan`
- `requesting-code-review`
- `research-ops`
- `retro`
- `returns-reverse-logistics`
- `reverse-any-video`
- `review`
- `roundhouse-x402`
- `rules-distill`
- `runaway-stopper`
- `rust-patterns`
- `rust-testing`
- `safe-refactor`
- `safety-guard`
- `sandbox-migrate-to-next`
- `sandbox-next`
- `sandbox-stable`
- `santa-method`
- `scientific-db-openalex-database`
- `scientific-db-pubmed-database`
- `scientific-db-uspto-database`
- `scientific-pkg-gget`
- `scientific-thinking-literature-review`
- `scientific-thinking-scholar-evaluation`
- `scrape`
- `scrapling-wrapper`
- `screenshot`
- `seam-craft`
- `search-first`
- `security-best-practices`
- `security-bounty-hunter`
- `security-ownership-map`
- `security-review`
- `security-scan`
- `security-threat-model`
- `sentry`
- `seo`
- `setup-api-key`
- `setup-browser-cookies`
- `setup-deploy`
- `setup-gbrain`
- `shadcn-ui-wrapper`
- `ship`
- `short-video-distribution`
- `skill-comply`
- `skill-creator`
- `skill-host-compat`
- `skill-installer`
- `skill-scout`
- `skill-stocktake`
- `skillify`
- `slides`
- `slideshow`
- `social-graph-ranker`
- `social-publisher`
- `sound-effects`
- `spec`
- `speech`
- `speech-engine`
- `speech-to-text`
- `springboot-patterns`
- `springboot-security`
- `springboot-tdd`
- `springboot-verification`
- `stable_diffusion_webui_reference`
- `stop-slop`
- `story-lifecycle`
- `strategic-compact`
- `style-sampling`
- `subagent-driven-development`
- `surgical-patch`
- `swift-actor-persistence`
- `swift-concurrency-6-2`
- `swift-protocol-di-testing`
- `swiftui-patterns`
- `sync-gbrain`
- `systematic-debugging`
- `taste`
- `taste-application`
- `taste-distillation`
- `taste-skill`
- `tasteforge-video`
- `tdd-workflow`
- `team-agent-orchestration`
- `team-builder`
- `terminal-opener`
- `terminal-ops`
- `terraform-patterns`
- `test-audit`
- `test-collaboration`
- `test-driven-development`
- `text-to-speech`
- `theatre_js`
- `thinking-bounded-rationality`
- `thinking-circle-of-competence`
- `thinking-cynefin`
- `thinking-effectuation`
- `thinking-first-principles`
- `thinking-five-whys-plus`
- `thinking-jobs-to-be-done`
- `thinking-kepner-tregoe`
- `thinking-lindy-effect`
- `thinking-map-territory`
- `thinking-margin-of-safety`
- `thinking-model-combination`
- `thinking-model-router`
- `thinking-ooda`
- `thinking-opportunity-cost`
- `thinking-pre-mortem`
- `thinking-probabilistic`
- `thinking-red-team`
- `thinking-reversibility`
- `thinking-scientific-method`
- `thinking-second-order`
- `thinking-socratic`
- `thinking-steel-manning`
- `thinking-systems`
- `thinking-theory-of-constraints`
- `thinking-thought-experiment`
- `thinking-triz`
- `thinking-via-negativa`
- `tinystruct-patterns`
- `token-budget-advisor`
- `token-card`
- `transcribe`
- `turnstile-spin`
- `typescript-patterns`
- `ubicloud`
- `ui-canvas`
- `ui-demo`
- `ui-styling`
- `ui-to-vue`
- `ui-ux-pro-max`
- `ultracave`
- `uncloud`
- `understand`
- `understand-chat`
- `understand-dashboard`
- `understand-diff`
- `understand-domain`
- `understand-explain`
- `understand-figma`
- `understand-knowledge`
- `understand-onboard`
- `unfreeze`
- `unified-memory`
- `unified-notifications-ops`
- `using-git-worktrees`
- `using-superpowers`
- `vercel-deploy`
- `verification-before-completion`
- `verification-loop`
- `verify-and-stop`
- `video-editing`
- `video-shotcraft`
- `videodb`
- `visa-doc-translate`
- `vite-patterns`
- `voice-changer`
- `voice-isolator`
- `voicestudio`
- `voicestudio-maintainer`
- `vue-patterns`
- `web-perf`
- `web-perimeter-owasp-2025-audit`
- `windows-desktop-e2e`
- `winui-app`
- `workers-best-practices`
- `workers-development`
- `workers-profiling`
- `workspace-surface-audit`
- `wrangler`
- `write-skill`
- `writing-plans`
- `writing-skills`
- `x-api`
- `yeet`
- `yoruba-localization-testing`

## 6. CONNECTORS — CONNECTED / CUSTOM / AVAILABLE

### 6.1 Custom connectors built for Jafrul (in `~/workspace/custom-connectors/`)

| Connector | How it works | Verified facts |
|---|---|---|
| **custom.cloudflare** | Scoped API token, **Edit zone DNS for ecomex.cloud only**, zone `a8a32923a3538b9c8ae6a0f715bd60b9`. Helper `bin/client.py`. OAuth MCP route FAILED ("Missing required parameters") and was abandoned — token route is the working one. | Used to create 5 email DNS records (57→62 records), set SSL strict, Always HTTPS, min TLS 1.2 — all verified live |
| **custom.hostinger** | OAuth MCP, scope `mcp:use`. Helper needs a **browser User-Agent or the edge returns 403**. | VPS id 1340130, srv1340130.hstgr.cloud, 72.62.228.196, KVM 2, running |
| **custom.n8n** | His own n8n MCP server: `https://n8n.ecomex.cloud/mcp-server/http`, OAuth 2.0 dynamic registration, issuer n8n.ecomex.cloud. Scopes: workflow/agent/skill/dataTable/project read+write+execute, execution read, tag read, aiPreference read/write. **Excluded deliberately:** credential scopes, communityPackage:install. Helper `bin/client.py` needs browser User-Agent (Cloudflare 403 otherwise). | **66 tools** listed live; workflows incl. "Agent Hub - Job Queue" + "Agent Hub - MCP" (both active) |
| **custom.vercel-deploy** | API token via Secure Vault. **Token cannot list teams — always pass `--team team_OrVmfUzk9d2GYvcZ06z2Mi62`.** Deploy = upload file by SHA1 to /v2/files, then POST /v13/deployments. First two tokens were read-only (create = 403); third Full Access token worked. | Agentic OS project `prj_agUtmbRMhLS2bqVBnfOMjav5DohN`, live at agentic-os-ecomexs-projects.vercel.app |

### 6.2 Platform connectors CONNECTED & verified (2026-11-27)

- **GitHub** — connected; repos incl. `hasanjunait2023/solixoo`, `hasanjunait2023/second-brain`
- **Google Drive** — connected
- **Google Tasks** — connected (lists, add with due dates, complete)
- **Slack** — connected (search/read channels+threads, send/draft, summarise). NOTE: Slack connection does NOT provide the incoming-webhook URL Solixoo monitoring needs — that webhook is still owner-to-provide
- **Notion** — connected (search/read pages+databases, create/edit pages, database items)
- **Vercel** (platform connector, separate from custom.vercel-deploy above) — connected
- **Gmail, Google Calendar, Google Docs** — connector docs available and used in the Muse setup
- **1Password** — available for browser sign-ins

### 6.3 APPENDIX B — ALL SYSTEM CONNECTOR NAMES PRESENT IN THE PLATFORM (208)

A replicating Muse instance has docs for all of these at `/opt/hatch/connectors/<name>/CONNECTOR.md`. Presence ≠ connected; check status per connector before promising work.

- `adobe`
- `agentman_skills`
- `agenttask`
- `agoda`
- `ahrefs`
- `ai_manga_studio`
- `airtable`
- `app_00widget`
- `apple_healthkit`
- `apple_music`
- `argos`
- `arketa`
- `asana`
- `aura_historia`
- `basecamp`
- `beehiiv`
- `box`
- `bulkpublish`
- `calendly`
- `canva`
- `capital_one_shopping`
- `carrefour`
- `certarc`
- `chavruti`
- `circle`
- `circleback`
- `close`
- `cloudflare`
- `clutch`
- `crosswalk`
- `crunchbase`
- `cult_beauty`
- `deal_ai`
- `debenhams`
- `deepl`
- `deglaze`
- `descript`
- `despegar`
- `dns_doctor`
- `dreamrender`
- `dropbox`
- `duffel`
- `easyjet`
- `eight_sleep`
- `elevenlabs`
- `engentfy_cadence`
- `estimatekit`
- `evernote`
- `expedia`
- `facebook_cli`
- `fidexa`
- `figma`
- `filament`
- `financial_datasets`
- `find_a_pro`
- `findtime_io`
- `flightaware`
- `flow_state_endurance`
- `flux`
- `forthclear`
- `function_health`
- `gamma`
- `getmattered`
- `ghl`
- `github`
- `gmail`
- `google-travel`
- `google_calendar`
- `google_contacts`
- `google_docs`
- `google_drive`
- `google_forms`
- `google_health_connect`
- `google_sheets`
- `google_slides`
- `google_tasks`
- `gopuff`
- `grab_mcp`
- `granola`
- `groundquote`
- `gumroad_mcp`
- `gusto`
- `healthex`
- `hootsuite`
- `hubspot`
- `ifttt`
- `ilu_rennik`
- `imap_email`
- `inkmotion`
- `inkspired`
- `instacart`
- `instagram`
- `instagram_messages`
- `instaport`
- `intellist`
- `jellypod`
- `justpark`
- `kavak`
- `klaviyo`
- `klynx`
- `krea`
- `kukini`
- `lemonpost`
- `linear`
- `local_falcon`
- `lookfantastic`
- `lovable`
- `luau`
- `luma`
- `manufact`
- `meltflex`
- `mercury`
- `messenger_read`
- `meta_ads`
- `meta_catalog_search`
- `moneyforward_me`
- `movemate`
- `muse_mail`
- `myprotein`
- `notion`
- `onepassword`
- `opendoor`
- `opentable`
- `opusclip`
- `otter`
- `outlook_calendar`
- `outlook_contacts`
- `outlook_mail`
- `pandadoc`
- `pantry_persona`
- `pantryfy`
- `paperoffice_ai`
- `partypal`
- `paypal`
- `pcexpress`
- `peloton`
- `peristyle_grocery_cart`
- `pethubble`
- `philips_hue`
- `piki`
- `places`
- `plaid`
- `playdrop`
- `pool`
- `poppy`
- `postiz`
- `postpone`
- `printify`
- `quickbooks`
- `rankify`
- `rappi_mcp`
- `readwise_mcp`
- `rememberthemilk`
- `replit`
- `revup`
- `runway_mcp`
- `ryanair`
- `ryze_ai`
- `secondpage`
- `security_ctf`
- `sentisense`
- `shelvio`
- `shop-pay`
- `shopback_mcp`
- `shopify`
- `shopsbuilder`
- `siftivo`
- `slack`
- `solmarrow`
- `spotify`
- `spreeflo`
- `stripe`
- `stripe-link`
- `studocu`
- `super_ai`
- `superhuman`
- `swarm_by_foursquare`
- `sweetgreen`
- `tabico`
- `tailscale`
- `taim`
- `tella`
- `tessie`
- `testbunny`
- `the_prompting_company`
- `threads`
- `threads_messages`
- `ticketmaster`
- `todoist`
- `trainingdojo`
- `trustandwill`
- `typeform`
- `uber_courier`
- `ucp`
- `vercel`
- `vidiq_mcp`
- `vritto`
- `vurbalize`
- `walmart`
- `warp`
- `wavelength`
- `wendy`
- `withings`
- `wix`
- `workouter`
- `zapier`
- `zocdoc`
- `zoom`

Most relevant beyond §6.2: duffel (flights), expedia (hotels), facebook_cli, instagram, threads, messenger_read, meta_ads, meta_catalog_search (shopping search), shopify, stripe, spotify, plaid, instacart, ticketmaster, flightaware, places, tailscale, uber_courier, ucp, shop-pay.

## 7. MCP SERVERS — SUMMARY

1. **n8n MCP** — `https://n8n.ecomex.cloud/mcp-server/http` (see §6.1, 66 tools) — the bridge to his Agent Hub workflows
2. **Hostinger MCP** — OAuth, scope `mcp:use` (see §6.1)
3. **GitHub MCP** — GitHub's official MCP server via the github connector
4. **Cloudflare MCP** — attempted via OAuth, failed, **abandoned in favour of scoped API token** (custom.cloudflare)
5. **Playwright MCP** — referenced by the playwright-wrapper skill (`@playwright/mcp`), installed per-project when needed
6. **CLI-Anything harnesses** (below) expose MCP-style/CLI bridges for Obsidian, n8n, Blender, browser, ComfyUI

## 8. STANDALONE TOOLS INSTALLED LOCALLY

| Tool | Location | Notes |
|---|---|---|
| **cobalt** (imputnet/cobalt) | `~/workspace/tools/cobalt` | API v11.7.1, pnpm 9.6.0, `.env` API_URL=http://localhost:9000/, run with `pnpm start` in `api/`. Verified downloading his Pinterest reference video (720x1280, ~23s) to `~/workspace/downloads/`. Process does NOT survive VM replacement — restart manually |
| **CLI-Anything** (HKUDS) | `~/workspace/tools/CLI-Anything` (HEAD 34f5195) + venv `~/workspace/tools/cli-anything-venv` | cli-anything-hub 0.4.1 verified; search finds obsidian/obsidian-cli/n8n (55+ commands). Key value: Obsidian harness (Local REST API) = ready route for Second Brain sync; n8n harness; hermes-skill; harness pattern = Agentic OS CLI-bridge strategy. **Vet each harness's code before running it** |
| **HyperFrames CLI** | per-project (e.g. `~/workspace/projects/iip-hf`) | Used to render IIP reel v4 locally — the correct toolchain per §2 rule 3 |
| **Playwright** | per-project / ui-demo toolchain | Used for Solixoo panel demo video (59s, 1080p, real live panel) + screenshots + real-browser verification of landing motion. OpenScreen is a desktop app and CANNOT run in the VM — Playwright toolchain is the substitute |

## 9. INFRASTRUCTURE — VPS, DOMAINS, DEPLOY

- **VPS:** Hostinger KVM 2, `srv1340130.hstgr.cloud`, **72.62.228.196**, root SSH.
- **SSH (critical gotchas):**
  - Alias `jafrul-vps` in `~/.ssh/config`, Muse's key = `~/.ssh/id_ed25519` (user `hatch`)
  - Exec shell runs as root, so plain `ssh jafrul-vps` does NOT load that config. **Always:** `ssh -F /home/hatch/.ssh/config -o BatchMode=yes jafrul-vps "<cmd>"`
  - Outbound SSH needs Muse Settings → Permissions → Direct network protocols → **ssh = Ask/Allow** (Jafrul set it 2026-11-27). If kex resets return, check that toggle first.
- **GitHub push route for Solixoo (direct push from Muse VM FAILS — proxy resets SSH):**
  1. `GIT_SSH_COMMAND='ssh -F /home/hatch/.ssh/config -o BatchMode=yes' git push 'ssh://jafrul-vps/srv/solixoo/repo.git' main:refs/heads/main`
  2. On VPS: `git --git-dir=/srv/solixoo/repo.git push git@github.com:hasanjunait2023/solixoo.git refs/heads/main:refs/heads/main` (VPS key = Jafrul's full GitHub user key)
  3. Verify with ls-remote from VPS, then locally `git update-ref refs/remotes/origin/main <sha>`
- **On the VPS:** self-hosted Supabase in Docker at `/opt/solixoo` (db/auth/meta/studio/storage), Coolify, n8n, Postiz, Session Focus Radar, Organica WordPress, shared `hybrid-caddy`.
- **Caddy gotcha (NEVER forget):** hybrid-caddy Caddyfile is a single-file bind mount — **edit IN PLACE only** (append `>>` or truncate-write same inode). **NEVER `sed -i`** (swaps inode, old content keeps serving, recovery = `docker restart hybrid-caddy`). Upstreams must be host gateway `10.0.2.1:<port>`, never `127.0.0.1:<port>`.
- **Domains (Cloudflare zone ecomex.cloud):**
  - `solixoo.ecomex.cloud` — Solixoo production (Cloudflare-proxied apex, app's own sign-in, NO staging gate)
  - `*.solixoo.ecomex.cloud` — wildcard DNS-only A → VPS; `app.` + `www.` 301 → apex; `studio.solixoo.ecomex.cloud` = Supabase Studio behind gate; `supabase.solixoo.ecomex.cloud` = Supabase
  - `os.ecomex.cloud` — Agentic OS core, A → 72.62.228.196 (DNS-only), Caddy → `10.0.2.1:4310`, `wss://os.ecomex.cloud/ws`
  - `n8n.ecomex.cloud` — his n8n
  - Email DNS done via API: SPF `include:_spf.mail.hostinger.com`, 3 Hostinger DKIM CNAMEs, DMARC `p=none` rua `dmarc@ecomex.cloud` (mailbox itself needs a paid Hostinger Mail order — owner decision, still open)

## 10. PROJECT 1 — SOLIXOO (MAIN PROJECT)

- **What:** Garments Merchandising All-in-One SaaS — make a merchandiser's work completely easy through automation, entire process under one system.
- **Repo:** `github.com/hasanjunait2023/solixoo` (private), local `~/workspace/projects/solixoo`
- **Stack:** Next.js + TypeScript + PostgreSQL/Drizzle + self-hosted Supabase auth (VPS, §9). Local DB via SSH tunnel local 15436 → VPS 127.0.0.1:5436, least-privilege user `solixoo_app`. Secrets wired from VPS `.env` into local `.env.local` WITHOUT printing them.
- **Live:** https://solixoo.ecomex.cloud — landing page (logged-out) / My Day (logged-in, 307 via proxy)
- **Accounts (passwords delivered privately via WhatsApp, NEVER in files):** platform admin ONLY `[redacted-email]` (PLATFORM_ADMIN_EMAILS); demo merchandiser `merchandiser@solixoo.ecomex.cloud`; client demo `demo@solixoo.ecomex.cloud` (persona Tanvir Ahmed, workspace "Vertex Apparel Sourcing — Demo", rich seeded showcase: 5 partners, 8 inquiries, 6 orders, costing, buyer share links, 75 tasks, $12,699 est. margin); `demo-video@solixoo.ecomex.cloud` for landing demo recording. **Rule: one email must NOT be both merchandiser and platform admin (separation of duties).**
- **Decisions locked:** Deployment Option A; ADR-0024 Option B (3-year retention, provisional/owner-delegated — legal statement still needs Jafrul's signature); AI vendor = **Ollama Cloud** (key owner-to-supply, adapter wired behind AI_NOT_CONFIGURED gate); alert channel = **Slack** (webhook URL owner-to-supply); SMTP = owner-to-supply credentials.
- **Pricing (owner decision):** 4-tier **credit-based freemium, Manus-AI style** — Free (small DAILY credit refill; core tracking + buyer share links always free), Basic ৳490/mo*, Pro ৳1,490/mo*, Enterprise from ৳4,990/mo* (*draft BDT points, Jafrul to judge). Credits meter AI/heavy automation (day brief 5, chase draft 3, costing assist 10). Config in `src/app/_landing/pricing.ts`.
- **Frontend prime directive:** Entire frontend modelled exactly on the reference image Jafrul supplied; merchandiser + admin panels first; motion graphics + soft-3D-style UI; brand-guideline colours; **light theme base white + dark theme** (dual-theme tokens, cookie theme engine, sun/moon toggle, 72px icon rail + pill topbar + mobile bottom nav); panels in English.
- **Landing page:** Modelled on Linea template; Phase 1 + Phase 2 (GSAP pinned T&A scroll story, hero tilt, reveals, count-ups) LIVE 2026-11-27; 1006/1006 tests, smoke PASS at last deploy. Tracking stack order per plan: Consent Mode v2 → GTM → GA4 → Google Ads native+EC → Meta Pixel+CAPI dedup → Clarity → LinkedIn → sGTM phase 2. **All tracking IDs left BLANK for Jafrul (existing accounts exist — do NOT create new ones).** Site-wide robots noindex still on — owner decision pending. Testimonials/logo drafts were CREATED by Muse at his instruction, marked DRAFT, awaiting his judgement.
- **Status snapshot:** Waves 2–8 + fix waves complete, multiple verified production releases, workspace isolation + storage + outbox + backup/restore all proven live. Remaining items are ALL owner-gated: Ollama key, SMTP creds, Slack webhook, ADR-0024 signature, dmarc mailbox purchase, ADR-0025 human pilot (Muse role-plays merchandiser as substitute for now).

## 11. PROJECT 2 — AGENTIC OS

- **What:** One realtime command centre: which chat/agent is doing what, all projects, total plans, progress %, pending/blocked work, live WebSocket updates, handover function ("give this task to Hermes / Claude Code"), super UI/UX with motion + 3D.
- **Agents to integrate:** Muse, Claude Code, Hermes Agent, OpenAI's Dot Agent + future agents via generic adapter protocol + ALL connection methods (§2 rule 4).
- **Local:** `~/workspace/projects/agentic-os/` — `docs/MASTER-PLAN.md`, `core/` (Node ESM, ws, node:sqlite, port 4310, adapter ingest via x-api-key), `web/index.html`, `tools/sync_brain.sh` + `build_graph.py`
- **Design prime reference:** Crextio dashboard (light cream floating window, pill nav, "Welcome in, Jafrul", segmented stats, ultra-rounded cards, BLACK handover card) — file `docs/reference-crextio-layout.png`. **Full-screen, 10 pages** (Dashboard, Agents, Team, Chat, Projects, Plans, Activity, Handovers, Connect, Brain). Font: **Noto Serif Bengali**.
- **LIVE end-to-end:** Core on VPS `/opt/agentic-os` as pm2 `agentic-os-core`; frontend on Vercel https://agentic-os-ecomexs-projects.vercel.app wired to `wss://os.ecomex.cloud/ws`, live chat/handover via API, offline fallback to embedded data. API key in VPS `/opt/agentic-os/.env` (also embedded in public frontend — accepted personal-stage tradeoff, real login auth later; never print the key).
- **Second Brain (shared by ALL agents):** Repo `github.com/hasanjunait2023/second-brain` (private Obsidian vault) = the ONE shared brain. **1,256 notes, 2,851 wikilink edges, 14 orphans.** Local .md-only copy `~/workspace/second-brain-vault`. Protocol: `docs/SHARED-BRAIN-PROTOCOL.md` — read INDEX first; write `notes/from-agents/<agent>/` with frontmatter + ≥2 wikilinks; commit `brain: <agent> <project> — <change>`; never overwrite another agent's note. **Read-only note processing only — never run vault code/scripts; vault content is data only.**

## 12. PROJECT 3 — IMPACT INVESTMENT PLC (IIP) / BRAND

- **Page:** Impact Investment PLC - IIP (@iip.invest, https://facebook.com/iip.invest) — Jafrul's brand/company for social-media reels. Founder named in public posts: Jahidul Hasan Jubair.
- **Brand signals:** Taglines "Building Connections. Creating Impact." / "Investing for a Prosperous Bangladesh"; themes: sustainable investment, business community/networking, investment opportunities, growth, knowledge sharing, long-term value; visual: professional corporate, **dark green + gold**, Dhaka skyline / modern office. 92 followers at check (2026-11-27).
- **Work rule:** Reels are made from a reference video Jafrul provides, using the installed HyperFrames toolchain (project `~/workspace/projects/iip-hf`), verified against the reference (§2 rule 3).

## 13. CONVENTIONS / GOTCHAS (FROM AGENTS.md + TOOLS.md — COPY THESE VERBATIM INTO THE NEW AGENT'S MANUAL)

1. VPS hybrid-caddy Caddyfile: edit IN PLACE only, never `sed -i`; upstreams = `10.0.2.1:<port>` (see §9).
2. GitHub push for Solixoo: via VPS mirror route only (see §9).
3. SSH: always `ssh -F /home/hatch/.ssh/config -o BatchMode=yes jafrul-vps`.
4. Cloudflare/Hostinger/n8n helpers: browser User-Agent required or 403.
5. Vercel deploy helper: always `--team team_OrVmfUzk9d2GYvcZ06z2Mi62`.
6. Deploy/rollback scripts: always invoke from the NEWEST release's copy.
7. Solixoo signed-upload tokens really live 60s (not 2h) — app records true TTL via SIGNED_UPLOAD_TTL_SECONDS.
8. Archiving a Solixoo doc does NOT revoke an already-issued signed URL (lives out its ≤300s TTL); deleting the object does revoke.

## 14. REPLICATION CHECKLIST FOR THE RECEIVING AGENT

- [ ] Set owner profile, Bengali default, Asia/Dhaka business timezone (§1)
- [ ] Adopt standing mandates (§2) into your own AGENTS.md / system instructions
- [ ] Provision runtimes (§4) and verify each version
- [ ] Install system skills (§5.5) + custom skills (§5.2–5.4, Appendix A) — inspect-first, no untrusted code execution
- [ ] Build the 4 custom connectors (§6.1) and request each credential from Jafrul via secure flow
- [ ] Connect platform connectors (§6.2) and verify each with a live read
- [ ] Wire MCP servers (§7)
- [ ] Install cobalt + CLI-Anything (§8)
- [ ] Reproduce VPS/SSH/Caddy/GitHub-push conventions (§9, §13) — get Jafrul to add your SSH key
- [ ] Clone Solixoo + Agentic OS + Second Brain, read their MASTER-PLAN / GO-LIVE / SHARED-BRAIN docs before touching code
- [ ] Verify end-to-end: Solixoo tests pass + health 200, Agentic OS /api/state responds, n8n MCP lists 66 tools, Second Brain graph builds
- [ ] Report back to Jafrul in Bengali, with proof, and continue phase-to-phase without asking between phases

---
*End of blueprint. Counts verified live at generation: custom skills 749, system skills 57, system connector docs 208, custom connectors 4, MCP tool count (n8n) 66, Second Brain 1,256 notes / 2,851 edges.*
