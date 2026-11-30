# ভিডিও #৬ — ফ্যান-লাইট জ্বালিয়ে বাইরে যাওয়া (v2) — BUILD.md

**Final file:** `videos/2026-12-02-06-fan-light-v2.mp4`
**Duration:** 37.48s (1124 frames, 30fps) — **Size:** 9,835,996 bytes (9.8 MB) — **md5:** `489c855b548f1abe7d7f657ccc4b1fbf`
**Format:** 1080×1920, H.264 + AAC — **Composition:** `BhulThekeShikhaEp06V2` (`remotion-project/src/CompositionEp06V2.tsx`, registered in `Root.tsx`)
**Calendar slot:** 2 December morning, 10:00 (video #6 in the 2/day pipeline)
**Story file:** `stories/2026-12-02-06-fan-light.md` — topic file `topics/2026-12-02-04-fan-light-jaliye.md`

## Script (narration verbatim — Helio TTS)

- **Hook:** "ঘর থেকে বেরিয়ে গেলাম — ফ্যান ঘুরছে, লাইট জ্বলছে, টিভি চলছে! 'একটু পরেই তো ফিরবো!' — কিন্তু ফিরলাম রাতে!"
- **Consequence:** "মাস শেষে বিদ্যুৎ বিল দেখে চোখ কপালে! ফ্যান-লাইট তো কেউ ব্যবহার করলো না — টাকাটা গেল অযথাই। দিনের পর দিন এমন চললে অঙ্কটা বড় হয়।"
- **Realisation:** "সেদিন বুঝলাম — বিদ্যুৎ খরচ চোখে দেখা যায় না বলেই বোঝা যায় না। ফ্যান-লাইট বন্ধ না করলে টাকাটা নীরবে বিলে যোগ হয়!"
- **Solution:** "এখন একটাই অভ্যাস — দরজার কাছে দাঁড়িয়ে একবার চোখ বুলিয়ে নিই। ফ্যান বন্ধ, লাইট বন্ধ, টিভি বন্ধ — তারপর বেরোই। পরিবারের সবাইকে একই নিয়ম শিখিয়েছি।"
- **Takeaway:** "বের হওয়ার আগে একবার চোখ বুলান — বিলটাই বাঁচবে।"

**Research grounding (qualitative only — no numbers/percentages in the script):** leaving fan/light/TV on in an empty room wastes electricity; the bill grows silently because the spend is invisible day to day, and over days/months the amount gets big; wasted electricity is bad for the environment, and unattended appliances on old wiring add risk. No real brand names, no real logos, no real bill amounts/numbers anywhere in the video. The on-screen text is a shortened version of the narration in places (e.g. the Solution scene shows 3 habits; the 4th habit — teaching the whole family the same rule — is narration-only).

## Timeline (30fps)

| Scene | Frames | Time | What happens |
|---|---|---|---|
| Hook | 0–199 | 0–6.63s | Moody portrait + code-drawn HookRoom card (spinning gold fan + glowing bulb + TV "টিভি চলছে" + "বাইরে যাচ্ছি…") + zoom-punch 1.14→1.32 + gold glow; tease chip at frame 90 (~3s) "শেষে বিল বাঁচানোর উপায়টা আছে!" |
| Sting | 199–223 | 6.63–7.43s | "ভুল থেকে শেখা" title card + "পর্ব ৬" |
| Mistake | 223–358 | 7.43–11.93s | RoomCard (fan + bulb + TV all ON, "খালি ঘর / সব চলছে", "ঘরে কেউ নেই — তবু সব চলছে…") + chips "ফ্যান চলছে" / "লাইট জ্বলছে"; **freeze frame at scene frames 72–96 (global 295–319, ~9.8–10.6s)** — fan stops, glow holds, card border turns red, chip "এই মুহূর্তটাই ভুল" **below the chips row** (v2 fix) |
| Consequence | 358–461 | 11.93–15.37s | Red bill card "বিদ্যুৎ বিল" (rising gold→orange→red bars + ↗ arrow, NO numbers) + "অযথা খরচ!" + "বিলের অঙ্ক" bar rising 10%→85% (visual metaphor) + "বাড়ছে!" |
| Realisation | 470–657 | 15.67–21.90s | Red alert card "বিদ্যুৎ খরচ / চোখে দেখা যায় না" (gold bulb icon) + chips "ফ্যান ✕" / "লাইট ✕" / "টিভি ✕" |
| Solution | 666–894 | 22.20–29.80s | Title "দরজায় দাঁড়িয়ে / একবার দেখুন" (84px, 2 lines) + "তিনটি সুইচ" + 3 CheckCards + "একটাই অভ্যাস।" |
| **SILENCE** | **903–918** | **30.10–30.60s** | **0.5s total silence by design (no music, no narration) — gold fan scales in alone inside a thin gold ring** |
| Takeaway | 918–1004 | 30.60–33.47s | "বের হওয়ার আগে / একবার চোখ বুলান / বিলটাই বাঁচবে।" (kinetic, gold highlights, fan in ring above) |
| End card | 1004–1124 | 33.47–37.47s | Loop portrait + recap + comment CTA + next-episode tease + tagline; loop-out fade [92,108] / overlay [90,108] — last frame = bare portrait at zoom 1.14, same as Hook frame 0 |

## What changed vs the v2+v3 standard

- **New visual motif — the gold ceiling fan + light bulb:** this episode's symbols are a gold fan (3 rounded-rect blades radiating from a hub, spun by CSS rotate — straight shapes only, NO arc paths anywhere, per the ep04 v1 lesson) and a gold bulb (circle + rect base + straight ray lines). They appear three times: small in the HookRoom card, large in the Mistake RoomCard, and the fan alone in the Takeaway (scales in during the silence, inside a thin gold ring), plus the bulb in the Realisation alert card and the Consequence bill card.
- **Mistake visualisation is a code-drawn RoomCard** (fan + bulb + TV in an empty room), not a real photo — deliberate, no brand risk.
- **Bill bars are qualitative** (rising gold→orange→red bars + arrow, no amounts, no numbers) — the "বিলের অঙ্ক" bar 10%→85% is a visual metaphor for "অঙ্কটা বড় হয়", not a measured figure.
- Everything else follows the standard exactly: font pairing (below), kinetic punch 1.22× (damping 18 / stiffness 340, word gap 30px), `scriptRuns()` mixed-script handling, ZoomPunch every ≤2s (19 punch frames), FLASH_RED at [368, 480], white-silver backgrounds except the deliberate dark moody hook portrait, narration-first music, loop ending, comment CTA + next-episode tease, 2 covers.

## v1 → v2 — what was wrong in v1 and what v2 fixed

v1 (`2026-12-02-06-fan-light-v1.mp4`, 9,831,634 bytes, md5 `7e16053f03b5ea96efdc7682ab28bc56`) was rendered and fully self-checked (16 frames viewed + audio measured). One flaw found:

1. **Freeze chip covered the chips row.** In v1 the "এই মুহূর্তটাই ভুল" chip sat at `top: 1010`, right on top of the "ফ্যান চলছে" / "লাইট জ্বলছে" chips — "ফ্যান" was half-hidden and "লাইট জ্বলছে" was half-hidden behind the red chip. (Same class as ep05 v1 flaw #1, but a different cause: the RoomCard is taller than ep05's ChargeSetup, so the chips row sits lower, exactly where the chip was.) **v2 fix:** chip moved to `top: 1150`, into the empty band between the chips row (~1090) and the kinetic block (~1330). Verified at 10.0s and 10.4s: the full card is visible (red border, frozen fan, bulb, TV, "ঘরে কেউ নেই — তবু সব চলছে…"), both chips fully visible, and the freeze chip sits cleanly below them.

v1 file and v1 composition (`CompositionEp06.tsx`, id `BhulThekeShikhaEp06`) stay on disk untouched as the discarded draft. v2 lives in `CompositionEp06V2.tsx` (id `BhulThekeShikhaEp06V2`).

## Assets + licences

- **Photo:** `remotion-project/public/photos/man-moody-v.jpg` — same hero portrait as ep02 v5 / ep04 v2 / ep05 v2 (moody young man).
- **Fonts (Google Fonts, OFL, free):** display = Noto Serif Bengali 900 / Playfair Display 900; body = Noto Sans Bengali 700/800 / Montserrat 600/700; accent = Tiro Bangla Italic. Files in `remotion-project/public/fonts/`.
- **Music:** same cheesepuff CC0 1.0 track as v4/ep02-v5/ep03/ep04/ep05 (`music-bed-v4.mp3`, mean −25.0 dB) — **no caption credit needed**. Ducked 0.50 under speech, 0.80 in gaps/sting/outro; outro restarts from 0.
- **Narration:** Helio TTS (`avocado_v2:MAI_03`), segments in `videos/ep06/`, joined file `videos/ep06/narration-full.mp3` (copied to `remotion-project/public/audio/narration-ep06.mp3`).

## Narration measurements (hand-measured, verbatim script)

| Segment | TTS speed | Duration |
|---|---|---|
| Hook | 115 | 6.648s |
| Consequence | 108 | 7.944s |
| Realisation | 108 | 6.240s |
| Solution | 105 | 7.584s |
| Takeaway | 110 | 2.856s |

Joined with hand-measured gaps (0.8s after hook for the sting, 0.3s between other segments, 0.5s silence before takeaway) → `narration-full.mp3` **33.426s, mean −19.6 dB, max −1.3 dB (no clipping)**. (Concat demuxer + libmp3lame re-encode, silence files `s08/s03/s05.mp3` copied from `videos/ep05/`, `join-list.txt`, all in `videos/ep06/`.) Quote marks omitted from the TTS text only; on-screen words keep the script.

## Sound design

- Whoosh on cuts [0, 199, 223, 358, 470, 666, 918, 1004]; pop on kinetic punches (60-frame list in the file); impact-bass 0.28 at [368, 480, 925]; chime 0.35 at [676, 692, 708, 1016].
- `riser.mp3` NOT used (measured ~silent, −57 dB peak).
- Music never louder than narration (0.50 under speech ≈ −31 dB vs narration mean −19.6 dB).

## Self-check results (v2 — PASS)

**Video:** ffprobe verified — 1080×1920, 30fps, H.264+AAC, 37.483s, 9,835,996 bytes, md5 `489c855b548f1abe7d7f657ccc4b1fbf`.
**Frames viewed (v1, 16 frames):** 0.2s (hook frame 0: portrait + HookRoom + first word "ঘর" ✓), 3.6s (tease chip + 2 hook lines ✓), 6.0s (hook lines 1–4 settled, "কিন্তু" starting ✓), 6.9s (sting mid-sweep ✓), 9.0s (RoomCard complete: fan + bulb + TV + labels + chips + kinetic "মাস শেষে / বিদ্যুৎ বিল দেখে" ✓), **10.0s (freeze FLAW: chip on the chips row ✗ — fixed in v2)**, 13.0s (bill card: bulb + "বিদ্যুৎ বিল" + rising bars + arrow + "অযথা খরচ!" + "বিলের অঙ্ক" bar ✓), 15.0s (bars full height, "বাড়ছে!", all 4 kinetic lines ✓), 17.0s (realisation: alert card + 2 chips + kinetic "বিদ্যুৎ খরচ" ✓), 20.0s (all 3 ✕ chips + 4 kinetic lines ✓), 24.0s + 27.0s (solution: title + "তিনটি সুইচ" + all 3 CheckCards ✓), 30.5s (silence beat: gold fan alone inside the ring ✓), 32.0s (takeaway lines 1–2, mid-animation ✓), 35.0s (end card complete: recap + CTA chip + "পরের পর্ব" tease + tagline ✓), 37.3s (last frame = bare portrait at zoom 1.14, no ghost text — matches Hook frame 0, loop works ✓).
**Frames viewed (v2, 6 frames):** 0.2s (hook frame 0, byte-identical to v1 ✓), 9.0s (RoomCard, unchanged ✓), **10.0s + 10.4s (freeze FIXED: chip below the chips row, both chips + full card visible, red border ✓)**, 30.5s (silence beat ✓), 37.3s (last frame = bare portrait, loop ✓).
**Audio (measured on the rendered v2 file):** silencedetect (−40 dB, ≥0.3s) finds a single silence **30.090–30.675s (0.585s)** — the designed 0.5s (frames 903–918) plus ~0.08s from the music bed's fade tail (the pre-silence gap at 894–903 plays the track past its ~29s fade point, so it is nearly silent; see Honest limits). volumedetect: **mean −20.2 dB, max −1.9 dB — no clipping**. No silent tail (music plays through the end card).

## Covers (2, extracted from v2)

- **Cover A** — `2026-12-02-06-fan-light-v2-cover-a.jpg` (66,968 bytes) — freeze frame at 10.0s (red border + "এই মুহূর্তটাই ভুল" chip below the chips row).
- **Cover B** — `2026-12-02-06-fan-light-v2-cover-b.jpg` (94,729 bytes) — hook frame at 3.6s (portrait + HookRoom + tease chip + 2 hook lines).

## End-card text

- Recap: "বের হওয়ার আগে একবার চোখ বুলান — বিলটাই বাঁচবে।"
- Comment CTA: "তুমি বেরোনোর আগে চেক করো তো? কমেন্টে লেখো।"
- Next episode tease: "পরের পর্ব: অগ্রিম টাকা দিয়ে ফেসবুক প্রতারণা"
- Tagline: "প্রতিদিন একটি ভুল, একটি শিক্ষা"

## Hook A / Hook B

- **Hook A (in the video, relatability-first):** "ঘর থেকে বেরিয়ে গেলাম — ফ্যান ঘুরছে, লাইট জ্বলছে, টিভি চলছে! 'একটু পরেই তো ফিরবো!'"
- **Hook B (alternative, rule-first):** "ফ্যান ঘুরছে খালি ঘরে — বিল উঠছে আপনার পকেট থেকে!"

## Honest limits

- Still NOT almioxra-style AI animation — the fan, bulb, TV, bill bars and arrow are code-drawn graphics, not filmed/AI-animated footage.
- The bill bars and the "বিলের অঙ্ক" bar are visual metaphors, not measured figures; the script itself keeps only qualitative claims.
- The measured silence is **0.585s, not exactly 0.5s** — the music bed's fade tail makes the 0.3s pre-silence gap nearly silent, so the beat runs ~0.08s long. It reads as a slightly longer dramatic pause; no narration or music is clipped, and the takeaway still punches in right after. (Closer to 0.5s than ep05 v2's 0.723s.)
- The Solution scene still has ~400px of breathing room between the header and the cards (structural space-between layout, with gold particle dots) — airy, not empty. Same as ep05 v2.
- The Consequence scene has a ~500px band between the bill card and the "বিলের অঙ্ক" bar (structural space-between layout) — airy, not empty.
- The 4th solution habit (teaching the whole family the same rule) is narration-only, not shown on screen.
- Same hero photo as ep02 v5 / ep04 v2 / ep05 v2 (man-moody-v.jpg) — deliberate series continuity, not a new shoot.
- The fan reads as a 3-blade ceiling fan from its top view; the blades are stylised rounded rects, not a photographed fan.
