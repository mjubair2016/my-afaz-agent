# INSTALL REPORT — Phase 2 Batch 1: Video/Motion Custom Skills

- **Date:** 2026-11-27 (Asia/Dhaka)
- **Owner:** Jafrul (hasanjunait2023@gmail.com, GitHub hasanjunait2023)
- **Scope:** Blueprint §5.2 — 24 video/motion repos → 179 folders (169 real + 10 wrappers)
- **Destination:** `~/workspace/custom-skills/`
- **Videos made:** 0 (install only)

## Result summary

| | Count |
|---|---|
| Repos verified via `git ls-remote` | 24 / 24 (0 failures) |
| Repos cloned (shallow, `--depth 1`) | 16 (8 wrapper-only repos not cloned, per blueprint) |
| Skill folders copied | **169** |
| Wrapper folders created | **10** |
| **Batch 1 total** | **179** (exactly the blueprint target) |
| Skipped-existing (already present with SKILL.md) | **0** |
| Failed copies | **0** (1 non-skill entry correctly not installed — see OpenMontage note) |
| Folders without SKILL.md after install | 0 (all 750 live folders verified) |
| Stray `.git` / `node_modules` in installed folders | none |
| Files > 2 MB in installed folders | none |

## Per-repo results

| Repo | Result | Folders |
|---|---|---|
| heygen-com/hyperframes | 15 | hyperframes, hyperframes-cli, hyperframes-registry, hyperframes-figma, media-use, remotion-to-hyperframes, reverse-any-video, slideshow, style-sampling, captions-overlay, changelog-video, cut-the-curve, motion-doctrine, oversized-cursor, seam-craft |
| iart-ai/motion-skills | wrapper | `iart_motion_skills_index` — index of 56 skills in 19 packs, fetch on demand |
| LottieFiles/motion-design-skill | 1 | motion-design |
| elevenlabs/skills | 12 | elevenlabs-agents, elevenlabs-dubbing, elevenlabs-music, elevenlabs-onboarding, elevenlabs-realtime, elevenlabs-setup-api-key, elevenlabs-sound-effects, elevenlabs-speech-engine, elevenlabs-speech-to-text, elevenlabs-text-to-speech, elevenlabs-voice-changer, elevenlabs-voice-isolator |
| getopenscreen/openscreen | 8 | openscreen-capture, openscreen-deliver, openscreen-demo, openscreen-effects, openscreen-motion, openscreen-review, openscreen-sound, openscreen-design (app itself NOT installed — desktop GUI) |
| FFmpeg/FFmpeg | wrapper | `ffmpeg_local` — uses local binary `/usr/bin/ffmpeg` 8.1.2, source not cloned |
| blender/blender | wrapper | `blender_reference` — NOT installed |
| remotion-dev/remotion | wrapper | `remotion_framework` — framework reference; installable skills are `remotion-*` |
| debpalash/VoiceStudio | 2 | voicestudio, voicestudio-maintainer |
| remotion-dev/skills | 14 | remotion-best-practices, remotion-captions, remotion-create, remotion-docs, remotion-elements, remotion-interactivity, remotion-license, remotion-maps, remotion-markup, remotion-multimedia, remotion-render, remotion-saas, remotion-studio, remotion-upgrade |
| Vincentwei1021/anything2explainer | 1 | anything2explainer |
| bangtutorial/bang-motion | 1 | bang-motion |
| showheyohtaki/motion-prompt | 1 | motion-prompt |
| Barty-Bart/motion-graphics | 6 | barty-explainer-default, barty-explainer-engaging, barty-explainer-high-energy, barty-motion-broll, barty-object-separation, barty-sound-effects |
| charlie947/motion-graphics-skills | 15 | charlie-animated-chart, charlie-apple-launch-film, charlie-brand-intake, charlie-launch-video, charlie-loop-cover, charlie-milestone-reveal, charlie-model-showdown, charlie-motion-brief-writer, charlie-motion-effects, charlie-motion-prompt-writer, charlie-newsletter-promo, charlie-reel-export, charlie-reference-to-motion, charlie-title-sequence-3d, charlie-vox-explainer |
| zhuyansen/awesome-opus-5.5-video + LeaddeOpenLab/awesome-opus-5-5-video-prompts | wrapper | `opus_video_prompt_library` — opus1: 2,997 works, 680 with prompt (337 full); opus2: 751 prompts. Fetch single prompts on demand; repos NOT copied (opus2 alone is ~750 MB of preview media) |
| motiondivision/motion | wrapper | `motion_library` — Motion animation library reference |
| Vincentwei1021/video-shotcraft | 1 | video-shotcraft |
| GraphiteEditor/Graphite | wrapper | `graphite_editor` — reference only |
| theatre-js/theatre | wrapper | `theatre_js` — reference only |
| beetbox/beets | wrapper | `beets_music_library` — reference only |
| OpenMontageInc/OpenMontage | 92 | all `openmontage-*` from `.agents/skills` (see note below) |
| AUTOMATIC1111/stable-diffusion-webui | wrapper | `stable_diffusion_webui_reference` — NOT installed, no models downloaded |

## Notes / deviations

1. **OpenMontage: 92 installed, 93rd entry is not a skill.** Upstream `.agents/skills/` now contains 93 entries; the extra one is `gsap/` — its own README states it "has no SKILL.md — it is not a loadable skill", it is a navigation map for the eight loadable `gsap-*` skills (all eight installed as `openmontage-gsap-*`). It was correctly skipped under the copy-only-SKILL.md rule. All 92 blueprint names verified present.
2. **opus2 clone was slow, not failed.** `LeaddeOpenLab/awesome-opus-5-5-video-prompts` took ~13 minutes to shallow-clone (748 MB, mostly preview GIFs/media) but completed with exit 0. It was inspected only; nothing from it was copied except the counts above into the wrapper.
3. **Scratch location.** `/tmp` is a 512 MB tmpfs and filled up during cloning, so shallow clones went to `~/workspace/.tmp-batch1/` instead (1.9 GB). The scratch dir was deleted after the install was verified. No repo code was executed at any point.
4. **Skipped on purpose (not counted as failures):** hyperframes `registry/blocks/*` and `scripts/fixtures/*` (not skills), elevenlabs `.agents/skills/update-skills-from-changelog` (meta skill, not in the blueprint's 12), voicestudio `.agents/skills/fastapi-python` and `vite` (not in blueprint's 2), OpenMontage `.claude/skills/*` (duplicate mirror of `.agents/skills`, incl. a `video_toolkit` underscore variant — the `.agents/skills` set is the complete one per blueprint).
5. **Size/binary exclusions applied:** `.git`, `node_modules`, `*.wasm`/`*.exe`/`*.bin`/`*.so`/`*.dll`, and every file > 2 MB were excluded (e.g. `anything2explainer/template/public/fonts/NotoSansSC.ttf`, all five `shotcraft/assets/audio/bgm/*.mp3`, `openscreen/design/openscreen-editor-v2.html`, two `openmontage-hyperframes-animation` `.mp4` assets).

## Safety

- Every repo verified with `git ls-remote` before cloning; all 24 OK, 0 failures.
- Shallow clones only; no install scripts, binaries, or repo code executed; no code run inside clones (no `git` commands inside clone dirs, no scripts).
- Only folders containing a `SKILL.md` were copied (plus the 10 blueprint wrappers, each a hand-written `SKILL.md`).

## Verification (live, after install)

- Batch 1 folders verified present with `SKILL.md`: 169 copied + 10 wrappers = **179**, missing = 0.
- Live `ls ~/workspace/custom-skills/ | wc -l` = **750** — this counts ALL batches (parallel Batch 2 / Cloudflare installs were running concurrently); Batch 1 contributed 179 of them. Blueprint total at generation was 749; the +1 is from parallel-batch work, not Batch 1 (Batch 1 installed exactly its 179 blueprint folders).
- Total size of `~/workspace/custom-skills/` at verification: 153 MB.
- No videos were made.
