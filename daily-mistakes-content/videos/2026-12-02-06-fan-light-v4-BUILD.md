# ভিডিও #৬ — ফ্যান-লাইট জ্বালিয়ে বাইরে যাওয়া (v4) — BUILD.md

**Final file:** `videos/2026-12-02-06-fan-light-v4.mp4`
**Duration:** 37.48s (1124 frames, 30fps) — **Size:** 10,197,589 bytes (10.2 MB) — **md5:** `b850242dfc4c0fb2c2275811f071f018`
**Format:** 1080×1920, H.264 + AAC — **Composition:** `BhulThekeShikhaEp06V4` (`remotion-project/src/CompositionEp06V4.tsx`, **Root.tsx-তে এখনো রেজিস্টার হয়নি — Afaz যোগ করবে**)
**Calendar slot:** 2 December morning, 10:00 (video #6 in the 2/day pipeline)
**Story file:** `stories/2026-12-02-06-fan-light.md` — topic file `topics/2026-12-02-04-fan-light-jaliye.md`

## v3 → v4: মিউজিক-স্ফীতি গ্যাপ ফিক্স (শুধু এটুকুই বদলেছে)

- **ত্রুটি (গ্যাপ-অডিটে ধরা পড়েছে):** v3-তে সিনের মাঝে ৩টি ৯-ফ্রেমের মিউজিক-স্ফীতি গ্যাপে কোনো ভিজ্যুয়াল সিন ছিল না — স্ক্রিন সম্পূর্ণ ফাঁকা সাদা হতো। v3 থেকে বের করা ৩টি গ্যাপ ফ্রেম (15.5s / 22.03s / 29.93s) তিনটিই ফাঁকা সাদা — md5 `d18f5bd0b8cc601d8ad7828e35c7943a` (একই স্বাক্ষর, #৮ v2-র ফাঁকা ফ্রেমের মতো)।
  - গ্যাপ ১: ফ্রেম 461–470 (15.37–15.67s) — Consequence শেষ (461) ও Realisation শুরু (470)-র মাঝে
  - গ্যাপ ২: ফ্রেম 657–666 (21.90–22.20s) — Realisation শেষ (657) ও Solution শুরু (666)-র মাঝে
  - গ্যাপ ৩: ফ্রেম 894–903 (29.80–30.10s) — Solution শেষ (894) ও Takeaway শুরু (903)-র মাঝে
- **ফিক্স (#৮ v3-এর প্যাটার্ন):** আগের সিনের duration ৯ ফ্রেম বাড়িয়ে গ্যাপ ঢাকা হয়েছে — বাড়তি ফ্রেমগুলো সিনের শেষ অবস্থা স্থির ধরে রাখে (প্রতিটি সিনের ভেতরের অ্যানিমেশন আগেই শেষ হয়: Consequence কাইনেটিক rel. 96-এ শেষ, Realisation rel. 182-এ, Solution ক্লোজিং rel. 224-এ)।
  - Consequence: `358–461` (dur 103) → `358–470` (dur **112**)
  - Realisation: `470–657` (dur 187) → `470–666` (dur **196**)
  - Solution: `666–894` (dur 228) → `666–903` (dur **237**)
  - Takeaway (903–1004), EndCard (1004–1124), মোট ফ্রেম (1124), MusicBed, Sfx, ন্যারেশন — সব হুবহু এক। **এখন ০–১১২৪ ফ্রেমের কোনো ফ্রেম আনকভার্ড নয়।**
- **v3 ফাইল ও কম্পোজিশন (`CompositionEp06V3.tsx`) ডিস্কে আছে** — v4-ই এখন FINAL; v3 আর পোস্ট হবে না।

## Script (narration verbatim — Helio TTS, v3 থেকে অপরিবর্তিত)

- **Hook:** "ঘর থেকে বেরিয়ে গেলাম — ফ্যান ঘুরছে, লাইট জ্বলছে, টিভি চলছে! 'একটু পরেই তো ফিরবো!' — কিন্তু ফিরলাম রাতে!"
- **Consequence:** "মাস শেষে বিদ্যুৎ বিল দেখে চোখ কপালে! ফ্যান-লাইট তো কেউ ব্যবহার করলো না — টাকাটা গেল অযথাই। দিনের পর দিন এমন চললে অঙ্কটা বড় হয়।"
- **Realisation:** "সেদিন বুঝলাম — বিদ্যুৎ খরচ চোখে দেখা যায় না বলেই বোঝা যায় না। ফ্যান-লাইট বন্ধ না করলে টাকাটা নীরবে বিলে যোগ হয়!"
- **Solution:** "এখন একটাই অভ্যাস — দরজার কাছে দাঁড়িয়ে একবার চোখ বুলিয়ে নিই। ফ্যান বন্ধ, লাইট বন্ধ, টিভি বন্ধ — তারপর বেরোই। পরিবারের সবাইকে একই নিয়ম শিখিয়েছি।"
- **Takeaway:** "বের হওয়ার আগে একবার চোখ বুলান — বিলটাই বাঁচবে।"

**Research grounding (qualitative only — no numbers/percentages in the script):** v2 BUILD.md দেখো। কোনো আসল ব্র্যান্ড/লোগো/বিলের অঙ্ক নেই।

## মডেল/ভিউ/মোশন বৈচিত্র্য (Boss-এর নিয়ম, v3 থেকে অপরিবর্তিত)

- হিরো: **woman-smile** (Pexels ID 19461456)
- হুক: **জুম-আউট ১.২৬→১.০৬, drift +২০**; HookRoom কার্ড **ডান দিকে** (right: ৪৪, rotate +৭°)
- এন্ড কার্ড ZoomPhoto ১.২৬→১.২৬ (হুক ফ্রেম ০-এর সাথে মিলিয়ে লুপ)

## Timeline (30fps) — v3 থেকে শুধু ৩টি duration বদলেছে

| Scene | Frames | Time | What happens |
|---|---|---|---|
| Hook | 0–199 | 0–6.63s | woman-smile portrait + code-drawn HookRoom card + zoom-OUT 1.26→1.06 + gold glow; tease chip at frame 90 (~3s) "শেষে বিল বাঁচানোর উপায়টা আছে!" |
| Sting | 199–223 | 6.63–7.43s | "ভুল থেকে শেখা" title card + "পর্ব ৬" |
| Mistake | 223–358 | 7.43–11.93s | RoomCard + chips "ফ্যান চলছে" / "লাইট জ্বলছে"; **freeze frame at scene frames 72–96 (global 295–319, ~9.8–10.6s)** — chip "এই মুহূর্তটাই ভুল" **below the chips row** |
| Consequence | **358–470** | 11.93–15.67s | Red bill card "বিদ্যুৎ বিল" (rising bars, NO numbers) + "অযথা খরচ!" + "বিলের অঙ্ক" bar 10%→85% + "বাড়ছে!" — **গ্যাপ ৪৬১–৪৭০ এখন এই সিনের শেষ অবস্থা ধরে রাখে** |
| Realisation | **470–666** | 15.67–22.20s | Red alert card "বিদ্যুৎ খরচ / চোখে দেখা যায় না" + chips "ফ্যান ✕" / "লাইট ✕" / "টিভি ✕" — **গ্যাপ ৬৫৭–৬৬৬ এখন এই সিনের শেষ অবস্থা ধরে রাখে** |
| Solution | **666–903** | 22.20–30.10s | Title "দরজায় দাঁড়িয়ে / একবার দেখুন" + "তিনটি সুইচ" + 3 CheckCards + "একটাই অভ্যাস।" — **গ্যাপ ৮৯৪–৯০৩ এখন এই সিনের শেষ অবস্থা ধরে রাখে** |
| **SILENCE** | **903–918** | **30.10–30.60s** | **0.5s total silence by design (no music, no narration) — gold fan scales in alone inside a thin gold ring** |
| Takeaway | 918–1004 | 30.60–33.47s | "বের হওয়ার আগে / একবার চোখ বুলান / বিলটাই বাঁচবে।" (kinetic, gold highlights, fan in ring above) |
| End card | 1004–1124 | 33.47–37.47s | Loop portrait (woman-smile) + recap + comment CTA + next-episode tease + tagline; last frame = bare portrait at zoom 1.26, same as Hook frame 0 |

## v2+v3 স্ট্যান্ডার্ড — যা যা আছে (v3 থেকে অপরিবর্তিত)

- **ফন্ট পেয়ারিং:** Noto Serif Bengali 900 / Playfair Display 900 (display); Noto Sans Bengali 700/800 / Montserrat 600/700 (body); Tiro Bangla Italic (accent)
- **১ সেকেন্ডের হুক:** ফ্রেম ০-তেই মুখ + HookRoom + প্রথম শব্দ "ঘর"
- **ওপেন-লুপ টিজ** ৩.০s: "শেষে বিল বাঁচানোর উপায়টা আছে!" → পে-অফ টেকঅ্যাওয়েতে
- **প্যাটার্ন ইন্টারাপ্ট ≤২s:** ১৯টি punch ফ্রেম (ZoomPunch); FLASH_RED [৩৬৮, ৪৮০]
- **ফ্রিজ ফ্রেম ০.৮s** (গ্লোবাল ২৯৫–৩১৯): লাল বর্ডার + "এই মুহূর্তটাই ভুল" চিপ — চিপ কার্ডের নিচে (top ১১৫০)
- **০.৫s নীরবতা টেকঅ্যাওয়ের আগে** (ফ্রেম ৯০৩–৯১৮ = ৩০.১–৩০.৬s) — মাপা: ০.৫৮৫s
- **শব্দ-শব্দ কাইনেটিক ক্যাপশন**; **সাউন্ড ডিজাইন:** whoosh (কাটে), impact-bass [৩৬৮, ৪৮০, ৯২৫], chime [৬৭৬, ৬৯২, ৭০৮, ১০১৬]
- **সিমলেস লুপ:** শেষ ফ্রেম = প্রথম ফ্রেমের পোর্ট্রেট (জুম ১.২৬)
- **মোটিফ:** সোনালি সিলিং ফ্যান + বাল্ব (সরলরেখার আকৃতি, কোনো arc-path নয়); হোয়াইট-সিলভার ব্যাকগ্রাউন্ড
- **মিউজিক:** cheesepuff CC0, ন্যারেশনের নিচে ০.৫০, গ্যাপে ০.৮০; outro restarts from 0
- **ন্যারেশন:** Helio TTS, v3-র `narration-ep06.mp3` হুবহু এক (পুনরায় রেকর্ড করা হয়নি)

## Assets + licences

- **Photo:** `remotion-project/public/photos/woman-smile-v.jpg` — Pexels ID 19461456, Pexels License
- **Fonts (Google Fonts, OFL, free):** আগের মতো, `remotion-project/public/fonts/`-এ
- **Music:** cheesepuff CC0 1.0 (`music-bed-v4.mp3`) — **no caption credit needed**
- **Narration:** `remotion-project/public/audio/narration-ep06.mp3` (Helio TTS, ৫ সেগমেন্ট; joined ৩৩.৪২৬s)

## Self-check results (v4 — PASS)

**Video:** ffprobe verified — 1080×1920, 30fps, H.264+AAC, 37.483s, 10,197,589 bytes, md5 `b850242dfc4c0fb2c2275811f071f018`.
**Audio (v4 vs v3, decoded-wav MD5):** `49d196d7a4563a9bc8f9cc3ea3aca7ee` **উভয়টিতে হুবহু এক — অডিও bit-identical**। তাই লেভেলও v3-র মতোই (mean −20.2 dB, max −1.9 dB, no clipping)। silencedetect (−40 dB, ≥0.3s): একটাই নীরবতা **30.090–30.675s (0.585s)** — v3-র সাথে হুবহু এক।
**Frames viewed (v4, 10 frames):**
- 0.2s (hook) — **v3-র সাথে byte-identical** (md5 `1c23abe4…`): NEW model woman-smile, মুখ পুরো ফ্রেমে ✓
- 3.6s (tease chip + হুক লাইন) — **v3-র সাথে byte-identical** (md5 `5098cbe6…`) ✓
- 10.0s (freeze) — **v3-র সাথে byte-identical** (md5 `2bf983a6…`): লাল বর্ডার, দুটো চিপ পুরো দেখা যায়, freeze চিপ চিপস রো-র নিচে ✓
- **15.5s (গ্যাপ ১) — Consequence শেষ অবস্থা: bill card (rising bars + ↗ + "অযথা খরচ!") + "বিলের অঙ্ক" bar ~৯০% + kinetic সম্পূর্ণ ("টাকাটা গেল অযথাই। দিনের পর দিন অঙ্কটা বড় হয়।") — আর ফাঁকা নয় ✓**
- **22.03s (গ্যাপ ২) — Realisation শেষ অবস্থা: alert card "বিদ্যুৎ খরচ / চোখে দেখা যায় না" + ৩টি ✕ চিপ + kinetic সম্পূর্ণ ("…টাকাটা নীরবে বিলে যোগ হয়!") — আর ফাঁকা নয় ✓**
- **29.93s (গ্যাপ ৩) — Solution শেষ অবস্থা: ৩টি CheckCard (ফ্যান/লাইট/টিভি বন্ধ করুন) + ক্লোজিং "একটাই অভ্যাস।" — আর ফাঁকা নয় ✓**
- 30.5s (silence beat) — gold fan alone inside the ring, no text ✓ (md5 v3 থেকে আলাদা — Particles-এর র‍্যান্ডম ডটের অবস্থান + ফ্যানের স্পিন অ্যাঙ্গেল; কনটেন্ট ঠিক আছে)
- 32.0s (takeaway) — ফ্যান রিংয়ে + "বের হওয়ার আগে / একবার" ✓
- 35.0s (end card) — **v3-র সাথে byte-identical** (md5 `0bd3dd61…`): recap + CTA + "পরের পর্ব: অগ্রিম টাকা দিয়ে ফেসবুক প্রতারণা" + tagline ✓
- 37.3s (last frame) — **v3-র সাথে byte-identical** (md5 `734f2cdc…`): bare portrait at zoom 1.26, no ghost text — loop works ✓
**Covers (v3 থেকে কপি — ফ্রেম byte-identical বলে অপরিবর্তিত):** `-v4-cover-a.jpg` (67,204 bytes, freeze 10.0s) / `-v4-cover-b.jpg` (85,822 bytes, hook 3.6s) / `-v4-proof-hook.jpg` (85,822 bytes)।

## End-card text (অপরিবর্তিত)

- Recap: "বের হওয়ার আগে একবার চোখ বুলান — বিলটাই বাঁচবে।"
- Comment CTA: "তুমি বেরোনোর আগে চেক করো তো? কমেন্টে লেখো।"
- Next episode tease: "পরের পর্ব: অগ্রিম টাকা দিয়ে ফেসবুক প্রতারণা"
- Tagline: "প্রতিদিন একটি ভুল, একটি শিক্ষা"

## Hook A / Hook B (অপরিবর্তিত)

- **Hook A (in the video, relatability-first):** "ঘর থেকে বেরিয়ে গেলাম — ফ্যান ঘুরছে, লাইট জ্বলছে, টিভি চলছে! 'একটু পরেই তো ফিরবো!'"
- **Hook B (alternative, rule-first):** "ফ্যান ঘুরছে খালি ঘরে — বিল উঠছে আপনার পকেট থেকে!"

## Honest limits (v3 থেকে অপরিবর্তিত)

- Still NOT almioxra-style AI animation — code-drawn graphics.
- The bill bars and the "বিলের অঙ্ক" bar are visual metaphors, not measured figures.
- The measured silence is **0.585s, not exactly 0.5s** — music fade tail।
- Solution/Consequence-তে structural airy band আছে (space-between layout) — খালি নয়।
- The 4th solution habit (teaching the whole family) is narration-only.
- **Frame 0 is a very tight close-up** (zoom-out 1.26 → HookRoom card slightly overlaps her right hair/ear edge; eyes/nose/mouth fully visible; full face clear by 3.6s).
- The fan reads as a 3-blade ceiling fan from its top view; stylised rounded rects.

## Rotation note (পরের পর্বের জন্য)

- #৬-এ **woman-smile** ব্যবহার হলো — #৮-এ woman-smile ব্যবহার কোরো না; MODELS.md রোটেশন অনুযায়ী man-older / man-glasses / woman-older / woman-blonde-এর একজন নাও। #৭-এ woman-moody ব্যবহার হয়েছে — #৬ (woman-smile) → #৭ (woman-moody) পরপর ভিন্ন মডেল ✓।

## File list

- `videos/2026-12-02-06-fan-light-v4.mp4` — **FINAL**
- `videos/2026-12-02-06-fan-light-v4-cover-a.jpg` / `-v4-cover-b.jpg` / `-v4-proof-hook.jpg` (v3 থেকে কপি)
- `videos/2026-12-02-06-fan-light-v3.mp4` — সুপারসিডেড ড্রাফট (৩টি ফাঁকা গ্যাপ) + `-v3-cover-a/b.jpg` + `2026-12-02-06-fan-light-v3-BUILD.md`
- `videos/2026-12-02-06-fan-light-v2.mp4` — ড্রাফট (একই মডেল বলে বাতিল) / `videos/2026-12-02-06-fan-light-v1.mp4` — ড্রাফট (freeze-chip ত্রুটি)
- `stories/2026-12-02-06-fan-light.md`
- `remotion-project/src/CompositionEp06V4.tsx` (id `BhulThekeShikhaEp06V4`) — **Root.tsx-তে রেজিস্টার করা বাকি (Afaz করবে)**
- `remotion-project/public/audio/narration-ep06.mp3`
