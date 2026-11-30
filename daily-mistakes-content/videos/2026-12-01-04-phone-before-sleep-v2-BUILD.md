# ভিডিও #৪ — ঘুমানোর আগে ফোন দেখতে দেখতে ঘুমানো (v2) — BUILD.md

**Final file:** `videos/2026-12-01-04-phone-before-sleep-v2.mp4`
**Duration:** 34.77s (1043 frames, 30fps) — **Size:** 9,216,409 bytes (9.2 MB) — **md5:** `ba14a861e7bc921c151c0d2693541b6b`
**Format:** 1080×1920, H.264 + AAC — **Composition:** `BhulThekeShikhaEp04V2` (`remotion-project/src/CompositionEp04V2.tsx`, registered in `Root.tsx`)
**Calendar slot:** 1 December morning (video #4 in the 2/day pipeline; #2 OTP published, #3 expired medicine v3 awaiting Boss's approval — untouched)
**Story file:** `stories/2026-12-01-04-phone-before-sleep.md`

## Script (narration verbatim — Helio TTS)

- **Hook:** "রাত বারোটা। চোখে ঘুম — হাতে ফোন। 'শেষ একটা ভিডিও, তারপর ঘুমাবো!' — এই শেষটাই আর আসে না!"
- **Consequence:** "একটা ভিডিও দেখতে দেখতে রাত দুইটা। সকালে অ্যালার্ম বাজে — চোখ জ্বলছে, মাথা ভারী। সারাদিন ঘুম ঘুম ভাব — কাজে মন বসে না।"
- **Realisation:** "সেদিন বুঝলাম — ফোনের আলোই ঘুম তাড়িয়ে দিচ্ছিল। মস্তিষ্ক ভাবছিল, এখনো দিন!"
- **Solution:** "এখন ঘুমানোর আধা ঘণ্টা আগে ফোন চার্জে বসিয়ে দিই — বিছানা থেকে দূরে। বই পড়ি, নাহলে চোখ বন্ধ করে শুয়ে থাকি। ঘুম আসবেই।"
- **Takeaway:** "ফোন ছাড়া ঘুমান — সকালটা বদলে যাবে।"

**Research grounding (qualitative only — no numbers/percentages in the script):** phone screens' blue light suppresses melatonin and delays sleep onset (Scientific American — Brainard/Chang; Schöllhorn et al., Commun Biol 2023); avoiding smartphone use in the last hour before bed is advisable (Oxford, Brain Communications 2024). No real brand names, no real app names/logos, no real phone brand logos anywhere in the video.

## Timeline (30fps)

| Scene | Frames | Time | What happens |
|---|---|---|---|
| Hook | 0–169 | 0–5.63s | Moody portrait + code-drawn night phone (gold crescent moon + "রাত ১২টা" + scrolling feed bars) + blue-light shock glow + 5 kinetic text blocks; tease chip at frame 90 (~3s) |
| Sting | 169–193 | 5.63–6.43s | "ভুল থেকে শেখা" title card |
| Mistake | 193–330 | 6.43–11.0s | Code-drawn feed phone (780px, scrolling skeleton feed cards) + chips "আর একটা দেখি" / "ঘুম আসছে না"; **freeze frame at scene frames 72–96 (global 265–289, ~8.8–9.6s)** — feed holds, phone border turns red, chip "এই মুহূর্তটাই ভুল" |
| Consequence | 330–419 | 11.0–13.97s | Red alarm card "সকালে অ্যালার্ম বাজছে" (shake) + "রাত ২টা" moon chip + energy drain bar "সকালের শক্তি" 100%→15% (visual metaphor) + "প্রায় শেষ!" |
| Realisation | 419–604 | 13.97–20.13s | Red alert card "ফোনের আলো ঘুম তাড়িয়ে দেয়" (gold moon icon) + chips "নীল আলো ✕" / "স্ক্রল ✕" / "রাত জাগা ✕" |
| Solution | 604–826 | 20.13–27.53s | Title "ফোন দূরে রাখুন" + "তিনটি অভ্যাস" + 3 CheckCards + "ঘুম আসবেই।" |
| **SILENCE** | **826–841** | **27.53–28.03s** | **0.5s total silence (no music, no narration) — gold crescent moon scales in alone** |
| Takeaway | 841–923 | 28.03–30.77s | "ফোন ছাড়া ঘুমান / সকালটা বদলে যাবে।" (kinetic, gold highlights) |
| End card | 923–1043 | 30.77–34.77s | Loop portrait + recap + comment CTA + next-episode tease + tagline; loop-out fade [92,108] / overlay [90,108] — last frame = bare portrait at zoom 1.14, same as Hook frame 0 |

## What changed vs the v2+v3 standard

- **New visual motif — the moon:** this episode's symbol is a gold crescent moon (night theme). It appears twice: small in the Hook's night phone, large in the Takeaway (scales in alone during the 0.5s silence, inside a thin gold ring).
- **Mistake visualisation is a code-drawn feed phone** (skeleton feed cards that scroll), not a real app UI — deliberate, no brand risk.
- **No phone-ring SFX** (the phone here is scrolled, not rung — unlike ep02's ringing phone).
- **Energy bar 100%→15%** is a visual metaphor for "সকালের শক্তি", not a measured figure.
- Everything else follows the standard exactly: font pairing (below), kinetic punch 1.22× (damping 18 / stiffness 340, word gap 30px), `scriptRuns()` mixed-script handling, ZoomPunch every ≤2s (18 punch frames), FLASH_RED at [340, 500], white-silver backgrounds except the deliberate dark moody hook portrait, narration-first music, loop ending, comment CTA + next-episode tease, 2 covers.

## v1 → v2 — what was wrong in v1 and what v2 fixed

v1 (`2026-12-01-04-phone-before-sleep-v1.mp4`, 9,102,747 bytes) was rendered and fully self-checked (20 frames viewed + audio measured). Two real flaws found:

1. **The gold crescent moon rendered as NOTHING — in both places.** v1 drew the moon with an SVG arc path (`M50 6 A44 44 0 1 0 50 94 A36 36 0 1 1 50 6 Z`, fill #A97E1F). In the rendered frames the moon was invisible: the Takeaway showed only the empty decorative ring during the silence beat, and the Hook's night phone showed no moon at all. A zoomed crop of the 28.0s frame confirmed the interior was empty white. (The checkmark SVG in the CheckCards — a stroked straight-line path — rendered fine, so SVG itself works; the arc-path crescent specifically does not render in this pipeline.) **v2 fix:** both moons rebuilt as a mask-based crescent — a solid gold disc (`r=44`) with an offset circle cut out via `<mask>` (`cx=70 cy=36 r=40`), mask ids `ep04MoonCut` (Takeaway) and `ep04NightMoonCut` (Hook phone). No arc path anywhere now. Verified in v2 frames: the crescent is clearly visible in the phone at 0.2s/5.4s and large in the Takeaway at 28.0s/29.5s.
2. **Solution scene dead band.** In v1 there was a ~430px empty white band between "তিনটি অভ্যাস" and the first CheckCard for the whole 7s scene. **v2 fix:** title 76→88px, subtitle 44→50px, card font 50→54px, card padding 36→44px, scene padding 100→80px, "ঘুম আসবেই।" 88→96px. Gap is now ~340px of breathing room with particle dots; cards 1 and 3 now wrap to two lines (clean). Verified at 24.0s/26.5s.

v1 file and v1 composition (`CompositionEp04.tsx`, id `BhulThekeShikhaEp04`) stay on disk untouched as the discarded draft. v2 lives in `CompositionEp04V2.tsx` (id `BhulThekeShikhaEp04V2`).

## Assets + licences

- **Photo:** `remotion-project/public/photos/man-moody-v.jpg` — same hero portrait as ep02 v5 (moody young man).
- **Fonts (Google Fonts, OFL, free):** display = Noto Serif Bengali 900 / Playfair Display 900; body = Noto Sans Bengali 700/800 / Montserrat 600/700; accent = Tiro Bangla Italic. Files in `remotion-project/public/fonts/`.
- **Music:** same cheesepuff CC0 1.0 track as v4/ep02-v5/ep03 (`music-bed-v4.mp3`, mean −25.0 dB) — **no caption credit needed**. Ducked 0.50 under speech, 0.80 in gaps/sting/outro; outro restarts from 0.
- **Narration:** Helio TTS (`avocado_v2:MAI_03`), segments in `videos/ep04/`, joined file `videos/ep04/narration-full.mp3` (copied to `remotion-project/public/audio/narration-ep04.mp3`).

## Narration measurements (hand-measured, verbatim script)

| Segment | TTS speed | Duration |
|---|---|---|
| Hook | 115 | 5.640s |
| Consequence | 108 | 7.224s |
| Realisation | 108 | 5.856s |
| Solution | 105 | 7.104s |
| Takeaway | 110 | 2.736s |

Joined with hand-measured gaps (0.8s after hook for the sting, 0.3s between other segments, 0.5s silence before takeaway) → `narration-full.mp3` **30.760s, mean −21.1 dB, max −0.7 dB (no clipping)**. (First join attempt with ffmpeg filter_complex produced a wrong 41.44s file — rebuilt correctly with the concat demuxer + pre-generated silence files `s08/s03/s05.mp3` + `join-list.txt`, all in `videos/ep04/`.) Quote marks omitted from the TTS text only; on-screen words keep the script.

## Sound design

- Whoosh on cuts [0, 169, 193, 330, 419, 604, 841, 923]; pop on kinetic punches (60-frame list in the file); impact-bass 0.28 at [340, 500, 860]; chime 0.35 at [614, 630, 646, 935].
- `riser.mp3` NOT used (measured ~silent, −57 dB peak).
- Music never louder than narration (0.50 under speech ≈ −31 dB vs narration mean −21.1 dB).

## Self-check results (v2 — PASS)

**Video:** ffprobe verified — 1080×1920, 30fps, H.264+AAC, 34.767s, 9,216,409 bytes.
**Frames viewed (v2, 10 frames):** 0.2s (hook + moon in phone ✓), 5.4s (all 5 hook lines settled, 7 frames before the cut at 169 ✓, tease chip ✓, moon ✓), 9.0s (freeze: red border + "এই মুহূর্তটাই ভুল" chip + frozen feed + both chips ✓), 20.5s + 24.0s + 26.5s (solution: title/cards/"ঘুম আসবেই।" clean, no collisions ✓), 28.0s (silence beat: gold crescent moon alone inside the ring ✓), 29.5s (takeaway lines + moon, no collision ✓), 33.5s (end card complete: recap + CTA chip + "পরের পর্ব" tease + tagline ✓), 34.6s (last frame = bare portrait at zoom 1.14, no ghost text — matches Hook frame 0, loop works ✓). Plus the 20 v1 frames for the scenes v2 did not change (sting, mistake, consequence, realisation) — all clean, no word collisions, no empty bands that stay empty (only ~1s staggered entrances, same as v5).
**Audio (measured on the rendered v2 file):** silencedetect (−40 dB, ≥0.3s) finds exactly the designed silence **27.533–28.033s (0.500s)** plus one 0.317s near-silence at 30.525–30.843s (takeaway narration tail + end-card music swell — a natural beat before the end card, not a defect). volumedetect: **mean −20.7 dB, max −3.1 dB — no clipping**. No silent tail (music plays through the end card).

## Covers (2, extracted from v2)

- **Cover A** — `2026-12-01-04-phone-before-sleep-v2-cover-a.jpg` (65,935 bytes) — freeze frame at 9.0s (red border + "এই মুহূর্তটাই ভুল" chip).
- **Cover B** — `2026-12-01-04-phone-before-sleep-v2-cover-b.jpg` (95,253 bytes) — hook frame at 3.6s (portrait + moon phone + tease chip + 4 hook lines).

## End-card text

- Recap: "ফোন ছাড়া ঘুমান, সকালটা বদলে যাবে।"
- Comment CTA: "তুমি রাতে কয়টা পর্যন্ত ফোন দেখো? কমেন্টে লেখো।"
- Next episode tease: "পরের পর্ব: সস্তা চার্জার সারারাত চার্জে"
- Tagline: "প্রতিদিন একটি ভুল, একটি শিক্ষা"

## Hook A / Hook B

- **Hook A (in the video, fear/relatability-first):** "রাত বারোটা। চোখে ঘুম — হাতে ফোন। 'শেষ একটা ভিডিও, তারপর ঘুমাবো!'"
- **Hook B (alternative, rule-first):** "ঘুমানোর আগে ফোন দেখলে ঘুম আসে না!"

## Honest limits

- Still NOT almioxra-style AI animation — the feed phone, alarm card, moon and energy bar are code-drawn graphics, not filmed/AI-animated footage.
- The "সকালের শক্তি 100%→15%" bar is a visual metaphor, not a measured figure; the script itself keeps only qualitative claims.
- The Solution scene still has ~340px of breathing room between the header and the cards (structural space-between layout, with gold particle dots) — airy, not empty.
- The 0.317s near-silence at 30.5–30.84s (takeaway tail → end-card music) is a beat, not a gap — the video never goes silent except the designed 0.5s.
- Same hero photo as ep02 v5 (man-moody-v.jpg) — deliberate series continuity, not a new shoot.
