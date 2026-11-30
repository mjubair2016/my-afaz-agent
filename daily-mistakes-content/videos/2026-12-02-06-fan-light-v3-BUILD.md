# ভিডিও #৬ — ফ্যান-লাইট জ্বালিয়ে বাইরে যাওয়া (v3) — BUILD.md

**Final file:** `videos/2026-12-02-06-fan-light-v3.mp4`
**Duration:** 37.48s (1124 frames, 30fps) — **Size:** 10,129,251 bytes (10.1 MB) — **md5:** `05f7157e9c4073be4a44f7270fa88308`
**Format:** 1080×1920, H.264 + AAC — **Composition:** `BhulThekeShikhaEp06V3` (`remotion-project/src/CompositionEp06V3.tsx`, registered in `Root.tsx`)
**Calendar slot:** 2 December morning, 10:00 (video #6 in the 2/day pipeline)
**Story file:** `stories/2026-12-02-06-fan-light.md` — topic file `topics/2026-12-02-04-fan-light-jaliye.md`

## Script (narration verbatim — Helio TTS, v2 থেকে অপরিবর্তিত)

- **Hook:** "ঘর থেকে বেরিয়ে গেলাম — ফ্যান ঘুরছে, লাইট জ্বলছে, টিভি চলছে! 'একটু পরেই তো ফিরবো!' — কিন্তু ফিরলাম রাতে!"
- **Consequence:** "মাস শেষে বিদ্যুৎ বিল দেখে চোখ কপালে! ফ্যান-লাইট তো কেউ ব্যবহার করলো না — টাকাটা গেল অযথাই। দিনের পর দিন এমন চললে অঙ্কটা বড় হয়।"
- **Realisation:** "সেদিন বুঝলাম — বিদ্যুৎ খরচ চোখে দেখা যায় না বলেই বোঝা যায় না। ফ্যান-লাইট বন্ধ না করলে টাকাটা নীরবে বিলে যোগ হয়!"
- **Solution:** "এখন একটাই অভ্যাস — দরজার কাছে দাঁড়িয়ে একবার চোখ বুলিয়ে নিই। ফ্যান বন্ধ, লাইট বন্ধ, টিভি বন্ধ — তারপর বেরোই। পরিবারের সবাইকে একই নিয়ম শিখিয়েছি।"
- **Takeaway:** "বের হওয়ার আগে একবার চোখ বুলান — বিলটাই বাঁচবে।"

**Research grounding (qualitative only — no numbers/percentages in the script):** একই, v2 BUILD.md দেখো। কোনো আসল ব্র্যান্ড/লোগো/বিলের অঙ্ক নেই।

## v2 → v3: মডেল বদল (Boss-এর নির্দেশ)

- **v2** (`2026-12-02-06-fan-light-v2.mp4`, 9,835,996 bytes, md5 `489c855b548f1abe7d7f657ccc4b1fbf`) — Afaz-এর QA পাস করেছিল, কিন্তু হিরো ছিল **man-moody** — #৩/#৪/#৫-এও একই মডেল।
- **Boss-এর standing rule (১৯:৫৪):** সব ভিডিওতে একই মডেল চলবে না — মডেল, ভিউ ও মোশনে বৈচিত্র্য আনতে হবে।
- **v3-তে হিরো বদল:** `woman-smile-v.jpg` — যুবতী নারী, বড় হাসি, নরম প্রাকৃতিক আলো, গাঢ় ব্যাকগ্রাউন্ড (Pexels ID 19461456, বাণিজ্যিক ব্যবহার OK, `MODELS.md`-তে নথিভুক্ত)। হালকা দৈনন্দিন গল্পের মুডের সাথে হাসিমুখ মেলে (MODELS.md নিয়ম ২)। MODELS.md-র রোটেশন মেনে: man-moody/man-smile নয় (#৩–#৬-এ ব্যবহার), woman-moody-ও নয় (#৭-এ ব্যবহার — #৬ ও #৭ একই দিনের পরপর পর্ব, একই মডেল চলবে না)।
- **v3-তে শুধু এটুকু বদলেছে:** হিরো ছবি (Hook + EndCard), হুকের জুম/ড্রিফট, HookRoom কার্ডের দিক (বাম → ডান)। গল্প, ন্যারেশন, মিউজিক, টাইমলাইন, সব সিন, সব কার্ড — হুবহু এক।
- v2 ফাইল ও কম্পোজিশন (`CompositionEp06V2.tsx`) ডিস্কে ড্রাফট হিসেবে আছে, পাবলিশ হয়নি।

## মডেল/ভিউ/মোশন বৈচিত্র্য (Boss-এর নিয়ম)

- হিরো: **woman-smile** (নতুন — #৬-এ প্রথম ব্যবহার)
- হুক: **জুম-আউট ১.২৬→১.০৬, drift +২০** — v2-র জুম-ইন (১.১৪→১.৩২, drift −২৬)-এর উল্টো; ep07-এর জুম-আউট (১.৩২→১.১০, drift +৩০) থেকেও আলাদা রেঞ্জ/ড্রিফট। ফ্রেম ০-তে মুখ টাইট ক্লোজ-আপ, জুম-আউটে পুরো মুখ খুলে আসে — রিভিল এফেক্ট।
- HookRoom কার্ড **ডান দিকে** (right: ৪৪, rotate +৭°) — v2-তে ছিল বামে (left: ৪৪, rotate −৭°)।
- এন্ড কার্ড ZoomPhoto ১.২৬→১.২৬ (হুক ফ্রেম ০-এর সাথে মিলিয়ে লুপ)।

## Timeline (30fps) — v2 থেকে অপরিবর্তিত

| Scene | Frames | Time | What happens |
|---|---|---|---|
| Hook | 0–199 | 0–6.63s | NEW moody portrait (woman-smile) + code-drawn HookRoom card (spinning gold fan + glowing bulb + TV "টিভি চলছে" + "বাইরে যাচ্ছি…") + zoom-OUT 1.26→1.06 + gold glow; tease chip at frame 90 (~3s) "শেষে বিল বাঁচানোর উপায়টা আছে!" |
| Sting | 199–223 | 6.63–7.43s | "ভুল থেকে শেখা" title card + "পর্ব ৬" |
| Mistake | 223–358 | 7.43–11.93s | RoomCard (fan + bulb + TV all ON, "খালি ঘর / সব চলছে", "ঘরে কেউ নেই — তবু সব চলছে…") + chips "ফ্যান চলছে" / "লাইট জ্বলছে"; **freeze frame at scene frames 72–96 (global 295–319, ~9.8–10.6s)** — fan stops, glow holds, card border turns red, chip "এই মুহূর্তটাই ভুল" **below the chips row** (v2 fix, v3-তেও ঠিক আছে) |
| Consequence | 358–461 | 11.93–15.37s | Red bill card "বিদ্যুৎ বিল" (rising gold→orange→red bars + ↗ arrow, NO numbers) + "অযথা খরচ!" + "বিলের অঙ্ক" bar rising 10%→85% (visual metaphor) + "বাড়ছে!" |
| Realisation | 470–657 | 15.67–21.90s | Red alert card "বিদ্যুৎ খরচ / চোখে দেখা যায় না" (gold bulb icon) + chips "ফ্যান ✕" / "লাইট ✕" / "টিভি ✕" |
| Solution | 666–894 | 22.20–29.80s | Title "দরজায় দাঁড়িয়ে / একবার দেখুন" (84px, 2 lines) + "তিনটি সুইচ" + 3 CheckCards + "একটাই অভ্যাস।" |
| **SILENCE** | **903–918** | **30.10–30.60s** | **0.5s total silence by design (no music, no narration) — gold fan scales in alone inside a thin gold ring** |
| Takeaway | 918–1004 | 30.60–33.47s | "বের হওয়ার আগে / একবার চোখ বুলান / বিলটাই বাঁচবে।" (kinetic, gold highlights, fan in ring above) |
| End card | 1004–1124 | 33.47–37.47s | Loop portrait (NEW model) + recap + comment CTA + next-episode tease + tagline; loop-out fade [92,108] / overlay [90,108] — last frame = bare portrait at zoom 1.26, same as Hook frame 0 |

## v2+v3 স্ট্যান্ডার্ড — যা যা আছে (v2 থেকে অপরিবর্তিত)

- **ফন্ট পেয়ারিং:** Noto Serif Bengali 900 / Playfair Display 900 (display); Noto Sans Bengali 700/800 / Montserrat 600/700 (body); Tiro Bangla Italic (accent)
- **১ সেকেন্ডের হুক:** ফ্রেম ০-তেই মুখ + HookRoom + প্রথম শব্দ "ঘর" — লোগোর আগে হুক
- **ওপেন-লুপ টিজ** ৩.০s: "শেষে বিল বাঁচানোর উপায়টা আছে!" → পে-অফ টেকঅ্যাওয়েতে
- **প্যাটার্ন ইন্টারাপ্ট ≤২s:** ১৯টি punch ফ্রেম (ZoomPunch); FLASH_RED [৩৬৮, ৪৮০]
- **ফ্রিজ ফ্রেম ০.৮s** (গ্লোবাল ২৯৫–৩১৯): লাল বর্ডার + "এই মুহূর্তটাই ভুল" চিপ — চিপ কার্ডের নিচে (top ১১৫০), চিপস রো-কে ঢাকে না
- **০.৫s নীরবতা টেকঅ্যাওয়ের আগে** (ফ্রেম ৯০৩–৯১৮ = ৩০.১–৩০.৬s) — মাপা: ০.৫৮৫s (নিচে দেখো)
- **শব্দ-শব্দ কাইনেটিক ক্যাপশন:** punch ১.২২×, damping ১৮ / stiffness ৩৪০, word gap ৩০px, `scriptRuns()` মিক্সড-স্ক্রিপ্ট
- **সাউন্ড ডিজাইন:** whoosh (কাটে), impact-bass [৩৬৮, ৪৮০, ৯২৫], chime [৬৭৬, ৬৯২, ৭০৮, ১০১৬]; riser.mp3 ব্যবহার করা হয়নি (−৫৭ dB peak, প্রায় নীরব)
- **সিমলেস লুপ:** শেষ ফ্রেম = প্রথম ফ্রেমের পোর্ট্রেট (জুম ১.২৬) — ফোন/টেক্সট ছাড়া খালি পোর্ট্রেট
- **মোটিফ:** সোনালি সিলিং ফ্যান + বাল্ব (সরলরেখার আকৃতি, কোনো arc-path নয়); হোয়াইট-সিলভার ব্যাকগ্রাউন্ড (হুকের ডার্ক মুডি পোর্ট্রেট ছাড়া সব সিন)
- **মিউজিক:** cheesepuff CC0, ন্যারেশনের নিচে ০.৫০, গ্যাপে ০.৮০; outro restarts from 0
- **ন্যারেশন:** Helio TTS, v2-র `narration-ep06.mp3` হুবহু এক (পুনরায় রেকর্ড করা হয়নি) — mean −১৯.৬ dB, max −১.৩ dB

## Assets + licences

- **Photo:** `remotion-project/public/photos/woman-smile-v.jpg` — Pexels ID 19461456, Pexels License (বিনামূল্যে, বাণিজ্যিক ব্যবহারসহ, অ্যাট্রিবিউশন বাধ্যতামূলক নয়)
- **Fonts (Google Fonts, OFL, free):** আগের মতো, `remotion-project/public/fonts/`-এ
- **Music:** cheesepuff CC0 1.0 (`music-bed-v4.mp3`) — **no caption credit needed**
- **Narration:** v2-র `remotion-project/public/audio/narration-ep06.mp3` (Helio TTS, ৫ সেগমেন্ট: Hook ১১৫ / Consequence ১০৮ / Realisation ১০৮ / Solution ১০৫ / Takeaway ১১০; joined ৩৩.৪২৬s)

## Self-check results (v3 — PASS)

**Video:** ffprobe verified — 1080×1920, 30fps, H.264+AAC, 37.483s, 10,129,251 bytes, md5 `05f7157e9c4073be4a44f7270fa88308`.
**Frames viewed (v3, 14 frames):** 0.2s (hook frame 0: NEW model woman-smile — মুখ পুরো ফ্রেমে, কাটা পড়েনি, বড় হাসি; HookRoom ডানে, fan+bulb+"টিভি চলছে"+"বাইরে যাচ্ছি…" পড়া যায়; প্রথম শব্দ "ঘর" ✓), 3.6s (tease chip + হুক লাইন ১–২ পরিষ্কার, মুখ পুরো দেখা যায় ✓), 9.0s (RoomCard complete: fan + bulb + TV + labels + chips + kinetic "মাস শেষে / বিদ্যুৎ বিল দেখে" ✓), **10.0s (freeze: লাল বর্ডার, দুটো চিপ পুরো দেখা যায়, freeze চিপ চিপস রো-র নিচে — v2 ফিক্স v3-তেও ঠিক ✓)**, 10.4s (freeze ধরে আছে, kinetic "ফ্যান-লাইট" শুরু ✓), 13.0s (bill card: bulb + "বিদ্যুৎ বিল" + rising bars + arrow + "অযথা খরচ!" + "বিলের অঙ্ক" bar ✓), 17.0s (realisation: alert card + ২ চিপ + kinetic "বিদ্যুৎ খরচ" ✓), 20.0s (৩টি ✕ চিপ + kinetic লাইন ✓), 24.0s + 27.0s (solution: title + "তিনটি সুইচ" + ৩টি CheckCard ✓), 30.5s (silence beat: gold fan alone inside the ring ✓), 32.0s (takeaway লাইন ১–২, ফ্যান রিংয়ে ✓), 35.0s (end card complete: recap + CTA chip + "পরের পর্ব: অগ্রিম টাকা দিয়ে ফেসবুক প্রতারণা" + tagline ✓), 37.3s (last frame = bare portrait at zoom 1.26, no ghost text — matches Hook frame 0, loop works ✓).
**Audio (measured on the rendered v3 file):** silencedetect (−40 dB, ≥0.3s) finds a single silence **30.090–30.675s (0.585s)** — v2-র মতোই (ডিজাইন 0.5s + music fade tail ~0.08s); volumedetect: **mean −20.2 dB, max −1.9 dB — no clipping** (v2-র সংখ্যার সাথে হুবহু এক — একই ন্যারেশন+মিউজিক)। No silent tail (music plays through the end card).

## Covers (2, extracted from v3)

- **Cover A** — `2026-12-02-06-fan-light-v3-cover-a.jpg` (67,204 bytes) — freeze frame at 10.0s (red border + "এই মুহূর্তটাই ভুল" chip below the chips row).
- **Cover B** — `2026-12-02-06-fan-light-v3-cover-b.jpg` (85,822 bytes) — hook frame at 3.6s (NEW model portrait + HookRoom on the right + tease chip + 2 hook lines).

## End-card text (অপরিবর্তিত)

- Recap: "বের হওয়ার আগে একবার চোখ বুলান — বিলটাই বাঁচবে।"
- Comment CTA: "তুমি বেরোনোর আগে চেক করো তো? কমেন্টে লেখো।"
- Next episode tease: "পরের পর্ব: অগ্রিম টাকা দিয়ে ফেসবুক প্রতারণা"
- Tagline: "প্রতিদিন একটি ভুল, একটি শিক্ষা"

## Hook A / Hook B (অপরিবর্তিত)

- **Hook A (in the video, relatability-first):** "ঘর থেকে বেরিয়ে গেলাম — ফ্যান ঘুরছে, লাইট জ্বলছে, টিভি চলছে! 'একটু পরেই তো ফিরবো!'"
- **Hook B (alternative, rule-first):** "ফ্যান ঘুরছে খালি ঘরে — বিল উঠছে আপনার পকেট থেকে!"

## Honest limits

- Still NOT almioxra-style AI animation — the fan, bulb, TV, bill bars and arrow are code-drawn graphics, not filmed/AI-animated footage.
- The bill bars and the "বিলের অঙ্ক" bar are visual metaphors, not measured figures; the script itself keeps only qualitative claims.
- The measured silence is **0.585s, not exactly 0.5s** — the music bed's fade tail makes the 0.3s pre-silence gap nearly silent (v2-তেও একই ছিল)।
- The Solution scene still has ~400px of breathing room between the header and the cards (structural space-between layout, with gold particle dots) — airy, not empty. Same as v2.
- The Consequence scene has a ~500px band between the bill card and the "বিলের অঙ্ক" bar (structural space-between layout) — airy, not empty.
- The 4th solution habit (teaching the whole family the same rule) is narration-only, not shown on screen.
- **Frame 0 is a very tight close-up** — the zoom-out starts at 1.26, so the face fills most of the frame and the HookRoom card slightly overlaps her right hair/ear edge (eyes, nose, mouth all fully visible; by 3.6s the full face is clear). It reads as an intentional close-up reveal — the zoom-out motion is the variety vs v2's zoom-in.
- The fan reads as a 3-blade ceiling fan from its top view; the blades are stylised rounded rects, not a photographed fan.

## Rotation note (পরের পর্বের জন্য)

- #৬-এ এখন **woman-smile** ব্যবহার হলো — পরের পর্বে (#৮, ৩ ডিসেম্বর সকাল) woman-smile ব্যবহার কোরো না; MODELS.md রোটেশন অনুযায়ী man-older / man-glasses / woman-older / woman-blonde-এর একজন নাও (মুড গল্পের সাথে মিলিয়ে)। #৭-এ woman-moody ব্যবহার হয়েছে — #৬ (woman-smile) → #৭ (woman-moody) পরপর ভিন্ন মডেল ✓।

## File list

- `videos/2026-12-02-06-fan-light-v3.mp4` — **FINAL**
- `videos/2026-12-02-06-fan-light-v3-cover-a.jpg` / `-cover-b.jpg`
- `videos/2026-12-02-06-fan-light-v2.mp4` — ড্রাফট (Afaz QA পাস, কিন্তু একই মডেল বলে বাতিল) + `-v2-cover-a/b.jpg` + `2026-12-02-06-fan-light-v2-BUILD.md`
- `videos/2026-12-02-06-fan-light-v1.mp4` — ড্রাফট (freeze-chip ত্রুটি)
- `stories/2026-12-02-06-fan-light.md`
- `remotion-project/src/CompositionEp06V3.tsx` (id `BhulThekeShikhaEp06V3`)
- `videos/ep06/narration-*.mp3`, `narration-full.mp3`
- `remotion-project/public/audio/narration-ep06.mp3`
