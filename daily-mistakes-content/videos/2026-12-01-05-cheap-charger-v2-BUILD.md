# ভিডিও #৫ — সস্তা চার্জার সারারাত চার্জে (v2) — BUILD.md

**Final file:** `videos/2026-12-01-05-cheap-charger-v2.mp4`
**Duration:** 39.21s (1176 frames, 30fps) — **Size:** 9,979,861 bytes (10.0 MB) — **md5:** `d51f22ddabee306e9790a6a0e35cc6f1`
**Format:** 1080×1920, H.264 + AAC — **Composition:** `BhulThekeShikhaEp05V2` (`remotion-project/src/CompositionEp05V2.tsx`, registered in `Root.tsx`)
**Calendar slot:** 1 December evening (video #5 in the 2/day pipeline; #4 phone-before-sleep v2 awaiting Boss's approval — untouched)
**Story file:** `stories/2026-12-01-05-cheap-charger.md`

## Script (narration verbatim — Helio TTS)

- **Hook:** "সস্তা চার্জার। দাম দুইশো টাকা। রাতে ঘুমানোর সময় ফোন চার্জে বসিয়ে দিলাম — 'চার্জ তো উঠছেই!' — কিন্তু ভেতরে কী হচ্ছে, দেখা যায় না!"
- **Consequence:** "কয়েক মাস পর ফোন গরম হতে শুরু করলো। ব্যাটারি ফুলে গেল, চার্জ শেষ হয়ে যায় তাড়াতাড়ি। একদিন মাঝরাতে চার্জার এত গরম হলো — হাত দিয়ে ছোঁয়া গেল না!"
- **Realisation:** "সেদিন বুঝলাম — সস্তা চার্জারে ভোল্টেজের ঠিক থাকে না। ব্যাটারি ধীরে ধীরে নষ্ট হচ্ছিল — চোখে দেখা যায়নি, কিন্তু ক্ষতি হচ্ছিল প্রতিদিন!"
- **Solution:** "এখন ভালো মানের, সার্টিফায়েড চার্জার ব্যবহার করি। ঘুমানোর সময় ফোন চার্জে রাখি না — চার্জ ৮০ শতাংশ হলেই খুলে ফেলি। চার্জে থাকা অবস্থায় ফোনে গেম বা ভিডিও চালাই না।"
- **Takeaway:** "চার্জার সস্তা নয় — ফোনটাই দামি।"

**Research grounding (qualitative only — no numbers/percentages in the script):** cheap/uncertified chargers lack voltage regulation and safety cut-offs → battery swelling, overheating, fire risk; the "unplug at 80%" guideline comes from the topic file `topics/2026-11-29-04-charger.md`. No real brand names, no real logos anywhere in the video. The on-screen text is a shortened version of the narration in places (e.g. the Solution scene shows 3 habits; the 4th habit — no games/videos while charging — is narration-only).

## Timeline (30fps)

| Scene | Frames | Time | What happens |
|---|---|---|---|
| Hook | 0–171 | 0–5.70s | Moody portrait + code-drawn charge phone (gold plug + "রাত ১২টা" + filling battery bar + "চার্জ হচ্ছে…") + zoom-punch 1.14→1.32 + red shock-glow; tease chip at frame 90 (~3s) "শেষে ফোন বাঁচানোর উপায়টা আছে!" |
| Sting | 171–195 | 5.70–6.50s | "ভুল থেকে শেখা" title card |
| Mistake | 195–330 | 6.50–11.0s | ChargeSetup card (phone + battery fill + qualitative heat meter "হালকা গরম / বেশি গরম / খুব গরম!") + chips "সস্তা চার্জার" / "সারারাত চার্জে"; **freeze frame at scene frames 72–96 (global 267–291, ~8.9–9.7s)** — battery + heat meter hold, card border turns red, chip "এই মুহূর্তটাই ভুল" **below the card** (v2 fix) |
| Consequence | 330–429 | 11.0–14.30s | Red heat card "চার্জার এত গরম — হাত দিয়ে ছোঁয়া গেল না!" (thermometer icon, red outline — v2 fix) + battery drain bar "ব্যাটারির চার্জ" 100%→20% (visual metaphor) + "তাড়াতাড়ি শেষ!" |
| Realisation | 429–684 | 14.30–22.80s | Red alert card "সস্তা চার্জারে ভোল্টেজ ঠিক থাকে না" (gold plug icon) + chips "ভোল্টেজ ✕" / "সুরক্ষা ✕" / "সারারাত চার্জ ✕" |
| Solution | 684–978 | 22.80–32.60s | Title "ভালো চার্জার ব্যবহার করুন" (84px, wraps to 2 lines) + "তিনটি অভ্যাস" + 3 CheckCards + "ফোনটাই দামি।" |
| **SILENCE** | **978–993** | **32.60–33.10s** | **0.5s total silence by design (no music, no narration) — gold plug scales in alone inside a thin gold ring** |
| Takeaway | 993–1056 | 33.10–35.20s | "চার্জার সস্তা নয় — / ফোনটাই দামি।" (kinetic, gold highlights, plug in ring above) |
| End card | 1056–1176 | 35.20–39.20s | Loop portrait + recap + comment CTA + next-episode tease + tagline; loop-out fade [92,108] / overlay [90,108] — last frame = bare portrait at zoom 1.14, same as Hook frame 0 |

## What changed vs the v2+v3 standard

- **New visual motif — the gold plug + lightning bolt:** this episode's symbol is a gold plug (straight-line SVG only — NO arc paths anywhere, per the ep04 v1 lesson). It appears three times: small in the Hook's charge phone, large in the Takeaway (scales in alone during the silence, inside a thin gold ring), and small in the Realisation alert card.
- **Mistake visualisation is a code-drawn ChargeSetup card** (phone + filling battery + heat meter), not a real product photo — deliberate, no brand risk.
- **Heat meter is qualitative** ("হালকা গরম / বেশি গরম / খুব গরম!") — no temperatures, no numbers.
- **Battery drain bar 100%→20%** is a visual metaphor for "চার্জ শেষ হয়ে যায় তাড়াতাড়ি", not a measured figure.
- Everything else follows the standard exactly: font pairing (below), kinetic punch 1.22× (damping 18 / stiffness 340, word gap 30px), `scriptRuns()` mixed-script handling, ZoomPunch every ≤2s (20 punch frames), FLASH_RED at [340, 440], white-silver backgrounds except the deliberate dark moody hook portrait, narration-first music, loop ending, comment CTA + next-episode tease, 2 covers.

## v1 → v2 — what was wrong in v1 and what v2 fixed

v1 (`2026-12-01-05-cheap-charger-v1.mp4`, 10,009,580 bytes, md5 `4f4c06d764541733c0365274b064f41d`) was rendered and fully self-checked (13 frames viewed + audio measured). Three flaws found:

1. **Freeze chip covered the card's content.** In v1 the "এই মুহূর্তটাই ভুল" chip sat at `top: 560`, right on top of the ChargeSetup card — it hid the "হালকা গরম" label, covered the battery bar's right end and part of the heat-wave zigzag. **v2 fix:** chip moved to `top: 1010`, into the empty band below the card and above the chips row. Verified at 9.0s: the full card is visible (zigzag, "গরম হচ্ছে", all three heat rows, battery bar, "চার্জ হচ্ছে…", "চার্জ তো উঠছেই…") and the chip sits cleanly below it.
2. **Thermometer icon barely read.** In v1 the tube was a pale `#F3D9D2` rect on a `#FFF4F1` card — nearly invisible, the icon looked like a small pin. **v2 fix:** added a red stroke (`stroke={RED} strokeWidth="3"`) to the tube rect. Verified at 12.0s: the thermometer now clearly reads (red outline tube + red fill + bulb).
3. **Solution scene dead band.** In v1 there was a ~500px empty white band between "তিনটি অভ্যাস" and the first CheckCard. **v2 fix:** title 76→84px, subtitle 50→54px, scene padding 80→64px. The title now wraps to two lines ("ভালো চার্জার ব্যবহার" / "করুন", clean, verified at 27.0s). The gap is still ~450px of breathing room with particle dots — better, but see Honest limits.

v1 file and v1 composition (`CompositionEp05.tsx`, id `BhulThekeShikhaEp05`) stay on disk untouched as the discarded draft. v2 lives in `CompositionEp05V2.tsx` (id `BhulThekeShikhaEp05V2`).

## Assets + licences

- **Photo:** `remotion-project/public/photos/man-moody-v.jpg` — same hero portrait as ep02 v5 / ep04 v2 (moody young man).
- **Fonts (Google Fonts, OFL, free):** display = Noto Serif Bengali 900 / Playfair Display 900; body = Noto Sans Bengali 700/800 / Montserrat 600/700; accent = Tiro Bangla Italic. Files in `remotion-project/public/fonts/`.
- **Music:** same cheesepuff CC0 1.0 track as v4/ep02-v5/ep03/ep04 (`music-bed-v4.mp3`, mean −25.0 dB) — **no caption credit needed**. Ducked 0.50 under speech, 0.80 in gaps/sting/outro; outro restarts from 0.
- **Narration:** Helio TTS (`avocado_v2:MAI_03`), segments in `videos/ep05/`, joined file `videos/ep05/narration-full.mp3` (copied to `remotion-project/public/audio/narration-ep05.mp3`).

## Narration measurements (hand-measured, verbatim script)

| Segment | TTS speed | Duration |
|---|---|---|
| Hook | 115 | 5.712s |
| Consequence | 108 | 7.488s |
| Realisation | 108 | 8.184s |
| Solution | 105 | 9.504s |
| Takeaway | 110 | 2.160s |

Joined with hand-measured gaps (0.8s after hook for the sting, 0.3s between other segments, 0.5s silence before takeaway) → `narration-full.mp3` **35.202s, mean −20.5 dB, max −0.5 dB (no clipping)**. (First join attempt with `-c copy` showed DTS warnings — re-encoded with libmp3lame and re-measured clean; concat demuxer + pre-generated silence files `s08/s03/s05.mp3` + `join-list.txt`, all in `videos/ep05/`.) Quote marks omitted from the TTS text only; on-screen words keep the script.

## Sound design

- Whoosh on cuts [0, 171, 195, 330, 429, 684, 993, 1056]; pop on kinetic punches (60-frame list in the file); impact-bass 0.28 at [340, 440, 1000]; chime 0.35 at [694, 710, 726, 1068].
- `riser.mp3` NOT used (measured ~silent, −57 dB peak).
- Music never louder than narration (0.50 under speech ≈ −31 dB vs narration mean −20.5 dB).

## Self-check results (v2 — PASS)

**Video:** ffprobe verified — 1080×1920, 30fps, H.264+AAC, 39.211s, 9,979,861 bytes, md5 `d51f22ddabee306e9790a6a0e35cc6f1`.
**Frames viewed (v2, 13 frames):** 0.2s (hook frame 0: portrait + charge phone + first word "সস্তা" ✓, byte-identical to v1), 3.6s (tease chip + 4 hook lines ✓), 5.4s (all 5 hook lines settled, before the cut at 171 ✓), **9.0s (freeze FIXED: chip below the card, full card visible, red border ✓)**, **12.0s (thermometer reads clearly now ✓)**, 16.0s + 20.0s (realisation: alert card + 3 chips + kinetic lines, no collisions ✓), **24.0s + 27.0s (solution: title wraps cleanly to 2 lines at 84px, all 3 CheckCards ✓)**, 32.9s (silence beat: gold plug alone inside the ring ✓), 34.5s (takeaway lines + plug, no collision ✓), 37.5s (end card complete: recap + CTA chip + "পরের পর্ব" tease + tagline ✓), 39.0s (last frame = bare portrait at zoom 1.14, no ghost text — matches Hook frame 0, loop works ✓).
**Audio (measured on the rendered v2 file):** silencedetect (−40 dB, ≥0.3s) finds a single silence **32.453–33.176s (0.723s)** — the designed 0.5s (frames 978–993) plus ~0.22s from the music bed's fade tail (the pre-silence gap at 969–978 plays the track past its ~29s fade point, so it is nearly silent; see Honest limits). volumedetect: **mean −20.7 dB, max −2.0 dB — no clipping**. No silent tail (music plays through the end card).

## Covers (2, extracted from v2)

- **Cover A** — `2026-12-01-05-cheap-charger-v2-cover-a.jpg` (71,730 bytes) — freeze frame at 9.0s (red border + "এই মুহূর্তটাই ভুল" chip below the card).
- **Cover B** — `2026-12-01-05-cheap-charger-v2-cover-b.jpg` (94,132 bytes) — hook frame at 3.6s (portrait + charge phone + tease chip + 4 hook lines).

## End-card text

- Recap: "চার্জার সস্তা নয় — ফোনটাই দামি।"
- Comment CTA: "তুমি কোন চার্জার ব্যবহার করো? কমেন্টে লেখো।"
- Next episode tease: "পরের পর্ব: ফ্যান-লাইট জ্বালিয়ে বাইরে যাওয়া"
- Tagline: "প্রতিদিন একটি ভুল, একটি শিক্ষা"

## Hook A / Hook B

- **Hook A (in the video, fear/relatability-first):** "সস্তা চার্জার। দাম দুইশো টাকা। রাতে ঘুমানোর সময় ফোন চার্জে বসিয়ে দিলাম — 'চার্জ তো উঠছেই!'"
- **Hook B (alternative, rule-first):** "চার্জার কিনতে গিয়ে দুইশো টাকা বাঁচালেন — ফোনটাই হারালেন!"

## Honest limits

- Still NOT almioxra-style AI animation — the charge phone, heat meter, thermometer, plug and drain bar are code-drawn graphics, not filmed/AI-animated footage.
- The battery drain bar 100%→20% and the heat meter ("হালকা / বেশি / খুব গরম") are visual metaphors, not measured figures; the script itself keeps only qualitative claims.
- The measured silence is **0.723s, not exactly 0.5s** — the music bed's fade tail makes the 0.3s pre-silence gap nearly silent, so the beat runs ~0.22s long. It reads as a slightly longer dramatic pause; no narration or music is clipped, and the takeaway still punches in right after. Not fixed in v2 (restarting the track for the gap would make the music jump twice in under a second).
- The Solution scene still has ~450px of breathing room between the header and the cards (structural space-between layout, with gold particle dots) — airy, not empty. The 84px title + tighter padding only shrank it from ~500px.
- CheckCard 2 ("ঘুমের সময় ফোন চার্জে রাখবেন না") wraps with "না" alone on line 2 — same known wrap as ep04's card 3.
- The 4th solution habit (no games/videos while charging) is narration-only, not shown on screen.
- Same hero photo as ep02 v5 / ep04 v2 (man-moody-v.jpg) — deliberate series continuity, not a new shoot.
