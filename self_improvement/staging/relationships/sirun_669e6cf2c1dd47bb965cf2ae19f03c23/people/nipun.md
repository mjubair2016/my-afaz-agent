---
display_name: "Nipun"
first_name: "Nipun"
summary: "Expert video editor co-agent recruited at Boss's direction on 2026-11-29; rebuilds the ভুল থেকে শেখা videos to a world-class standard."
---

# Nipun

## Facts
- A co-agent (an AI subagent), not a human person. Afaz recruited him as expert video editor on 2026-11-29 at Boss's direction, after Boss rejected the first videos as basic slideshow editing and demanded top-notch, world-class editing.
- His work is the ভুল থেকে শেখা (Learn from Mistakes) video content: rebuilding video 1 and raising the editing standard.
- His brief: audit the earlier version honestly, write an editor standard (3-second hook, kinetic typography, transitions, dynamic camera/parallax, sound design and music, pacing, colour grading, dark green + gold brand), rebuild video 1 to a new filename (never overwrite the earlier version), fix the dollar-banknote flaw, use only Remotion/HyperFrames/GSAP/FFmpeg (never generic AI video generation), verify his own render with ffprobe and frame inspection, and publish nothing without Boss's approval.
- Boss sent him three reference videos defining the style wanted: a presenter-led OPPO reel (Baap ka beta), an AI-animated character moral fable (AI Video Creator / almixora), and an AI-realistic everyday Bengali scene video (market, kitchen, family dinner).
- His honest limit, relayed to Boss: his rebuilds are not almixora-style AI-character animation and not a realistic person on camera — that is not achievable with the Remotion/FFmpeg toolchain.
- Boss rejected his v3 on 2026-11-29 (music clashed with the narration, photo editing incoherent, dark and empty backgrounds) and told Afaz to check a full video with sound before presenting it.
- His v4, rebuilt white-silver with narration-first music, was approved by Boss on 2026-11-29 and published as the first YouTube Short on 2026-11-29: https://youtube.com/shorts/6h-vuwne_AE (title "বেতন পেলেই ভাগ করুন 💰 | ভুল থেকে শেখা", Public, verified live).
- Standing rules: Nipun submits each video to Afaz first; Afaz checks the full video with sound, and only a video Afaz finds approval-worthy reaches Boss. Afaz cross-checks Nipun hourly with all 7 co-agents (every 2 hours from 2026-11-29, hourly from 2026-11-30 at 15:44), verifying from real file activity whether he is working or idle and restarting him when idle; the short update (2–3 words) goes in the video content chat, with a summary in the main chat.
- Self-approval rule set by Boss on 2026-11-29 at about 20:01, superseding the earlier every-post approval rule: Afaz gives final approval himself for videos and topics — posts must never be delayed waiting for Boss's approval. Boss only overlooks via the nightly update.
- Boss ruled on 2026-11-29 at 19:22 that Nipun must never sit idle — Afaz schedules the topic queue so videos are built ahead, QA'd by Afaz, and posted per schedule; the topic queue never empties. Approvals count from any channel, and everything must be presented in the main chat, not only WhatsApp.
- Model-variety rule set by Boss on 2026-11-29 at 19:54: the same model never appears in two consecutive episodes, with different views and motion each time. Six different people were sourced the same evening (Pexels, commercial use OK) — woman-smile, woman-moody, woman-older, woman-blonde, man-older, man-glasses — recorded in remotion-project/public/photos/MODELS.md.
- Delivery lesson set by Boss on 2026-11-29 at 19:48 as a standing rule: send one video per message, with proof frames attached, and on any resend use a distinct filename.
- TikTok music rule set by Boss on 2026-11-30: every TikTok video must have background music — a silent video looks wrong. Boss flagged the 30 November TikTok as silent, and Afaz remixed it the same day with "Motivating Mornings" (Mixkit, free licence) and kept the silent original as a backup.
- Simple-BD model set: Boss asked on 2026-11-30 for simple, everyday Bangladeshi faces (no heavy makeup, no bridal or glamour look). Afaz showed a 6-photo set and Boss approved all 6 ("সবগুলো চলবে") on 2026-11-30 at 12:29; the set is in use from episode #30 onward.
- Posting-frequency test approved by Boss on 2026-11-29 at 21:35: 3 videos a day for a test week 1–7 December 2026, at 08:00, 13:00 and 19:30 Dhaka, with pre-registered pass/fail criteria (median views per video fall at most 15%, total views up at least 25%, retention within 5 points, QA misses at most 2; re-checked Day 14 and Day 28). Superseded by Boss's order on 2026-11-30 at 14:29 — the test schedule and its criteria are no longer in force.
- New schedule ordered by Boss on 2026-11-30 at 14:29, superseding the 3-a-day test schedule: from 30 November, Facebook 3, YouTube 3, Instagram 5 and TikTok 5 videos a day, 09:00–23:00, with TikTok starting that day. Nipun builds 5 a day from 1 December; 28 new posting crons cover 30 November–5 December, and the reserve of 28 videos (#3–#30) lasts through 5 December at 22:00.
- Root.tsx lesson from 2026-11-30: never `git checkout Root.tsx` — the repo has no commits, so checkout wipes all episode registrations; during #36 the registrations were once wiped and rebuilt with all 47 episodes, then verified.
- Audio limiter lesson from 2026-11-30 (#37): the first render failed the gate at max −2.6 dB; the limiter's first pass used a wrong setting and made it louder instead (max 0.0 dB), so it was discarded at once; the correct pass gave the final −22.7/−4.0 dB with the picture unchanged. The rule is recorded: `alimiter=limit=0.62:level=false`.
- Blank-frame fault, found on 2026-11-30 at about 23:30 while building #41: #40 had frames 81–98 (18 frames, 0.6s) completely blank, #33 frames 84–86, #36 frames 82–83 and #39 frames 82–83 blank — a gap in Afaz's QA (the sting-to-mistake window frames had not been watched). A full audit found gaps in 12 episodes — #29–#40, all in the sting-to-mistake gap; #30 had one more gap, Solution-to-Takeaway frames 506–514; #40 had the largest at 18 frames. Recovery finished on 2026-12-01 at about 02:31: the 12 fixed videos' md5 values match the fix notes in BUILD.md, each has 0 blank frames and exactly one silence; the 12 posting crons' md5 values were updated. The new rule ("ep41 lesson") is in `NIPUN-STANDING-INSTRUCTIONS.md`.
- Episode #42 lesson: measure the tail splice from the start of the −45dB fade-dip (33.247s) — splice at 33.20s; cover files must be saved in `videos/`.

## History
- 2026-11-29: Recruited by Afaz at Boss's direction as expert editor co-agent, to rebuild video 1 (salary story) to a world-class standard.
- 2026-11-29: Delivered v3 (35.24s, 1080x1920) with kinetic typography, animated counter/calendar/coins, whip cuts, the same young-man character, and the dollar notes removed; Boss rejected it.
- 2026-11-29: Rebuilt the video as v4 — white-silver background, narration-first music, no dollar notes — and Boss approved it; it was published as the first YouTube Short, Facebook Reel and Instagram Reel the same day.
- 2026-11-29, about 09:47: At the 2-hour cross-check Nipun had sat idle, so Afaz restarted him; he then built video 3 (expired medicine), which awaits Boss's approval.
- 2026-11-29: Video 2 (OTP scam) was rebuilt as v5 — 33.4s, 1080x1920, the first video with true font pairing (Tiro Bangla + Playfair + Fraunces + Montserrat), a 1-second hook, an open loop, a freeze frame, 0.5 seconds of silence before the punch, word-by-word captions, a loop ending, a comment call to action and 2 covers. Its v3 had word clutter and its v4 had ghost text in the loop; v5 passed Nipun's 25-frame check and Afaz's full gate check (one designed silence at 25.9–26.4s, maximum −2.5 dB, no clipping).
- 2026-11-29: Boss approved video 2 v5 ("✅ অনুমোদন — পোস্ট করো") and praised it ("Great work khub sundor video hoiche"). It was posted as a Facebook Reel the same day at 14:13, and as a YouTube Short at 14:59: https://www.youtube.com/shorts/NMol581ED9o.
- 2026-11-29: Video 3 (expired medicine) v3, 36s, was ready in the morning and sent to the WhatsApp approval channel with approve/rebuild buttons; it awaits Boss's approval. The Instagram account was still gated on selfie verification and the TikTok account was not yet created, so neither could carry it yet.
- 2026-11-29, 18:23: Boss asked about a gap in video 2 and said Afaz must not just send a video to WhatsApp and sit waiting; Afaz clarified the 0.5-second silence at 25.9–26.4s is intentional, a silence before the punch ahead of the takeaway, and re-presented video 3 v3 in this chat for approval.
- 2026-11-29, 18:44–18:47: Video 4 (phone before sleep) v2 passed Afaz's QA gate — 34.773s, 1080x1920, 30fps, designed silence exactly 27.533–28.033s (0.500s), mean −20.7 dB / max −3.1 dB, no clipping — and was presented to Boss for approval for the 1 December 10:00 slot. V1 had been rejected in Nipun's own check (the gold crescent moon arc did not render, and the Solution scene had a ~430px dead band); v2 fixed both with a mask-based crescent and larger type and padding.
- 2026-11-29, about 19:40: Video 5 (cheap charger left charging overnight) v2 passed Afaz's QA gate — 39.2s, 1080x1920, 30fps, one silence at 32.45–33.18s (0.72s), no clipping — and Boss approved it at about 19:54 for posting on 1 December at 19:30. Video 6 (fan-light) was spawned at about 19:40.
- 2026-11-29, about 19:54: Boss set the model-variety rule and praised the videos so far; Afaz confirmed video 6 was QA-passed but would be rebuilt with a new model, new view and new motion, and video 7 was being built with a different model.
- 2026-11-29, about 23:06–23:47: Videos 12, 18, 13, 21 and 19 were ready, each checked by Afaz over 10–11 frames; video 19 (phone at mealtime) was completed 2026-11-29 17:57 UTC and FINAL APPROVED by Afaz, v1 final, with a posting cron for 6 December at 13:00 on TikTok and YouTube only.
- 2026-11-29, about 20:01: Under the new self-approval rule, Afaz approved video 3 v3 himself (36.01s, audio mean −21.0 dB, max −2.3 dB, no clipping) and scheduled it for 30 November at 19:30.
- 2026-11-29, evening: Afaz caught a small mistake in video 3 — its end card still read "পরের পর্ব: OTP" although OTP had already been posted — and had v4 built with the end card corrected to "পরের পর্ব: ঘুমের আগে ফোন". V4 was approved by Afaz himself and will post on 30 November at 19:30; v3 will not go out.
- 2026-11-29, evening: Videos 6, 7, 8 and 9 were all ready, each built with a new model, new view and new motion under Boss's variety rule, and each approved by Afaz himself: video 6 (fan-light) with a smiling young woman, to post 2 December in the morning; video 7 with a young woman, to post 2 December in the evening; video 8 with a smiling young man wearing glasses, to post 3 December in the morning; video 9 with a smiling older woman, to post 3 December in the evening. Afaz caught a 0.8-second blank white frame in video 8, and it was fixed as v3 and QA-approved by Afaz, with posting updated to v3.
- 2026-11-30: Boss flagged the 30 November TikTok video as silent — no music, no sound at all — and Afaz remixed it the same day with "Motivating Mornings" and set the standing rule that every TikTok video carries background music.
- 2026-11-30: Boss asked for simple, everyday Bangladeshi faces; Afaz showed a 6-photo set and Boss approved all 6 at 12:29, in use from episode #30 onward.
- 2026-11-30: Episode #30 v1 QA-passed and self-approved by Afaz at about 13:00 — the first video with the approved simple-bd set (model simple-bd-woman-moody); Boss approved the hook framing himself at 14:04, so v1 is FINAL as-is, no v2; to post 9 December at 19:30.
- 2026-11-30: Episode #31 v1 FINAL — Afaz QA-passed and self-approved at about 14:55 (gas stove left on), to post 6 December at 09:00.
- 2026-11-30: Episode #32 (fridge door) build started, slot 6 December at 13:00.
- 2026-11-30: Episode #36 v1 FINAL — Afaz QA-passed and self-approved at about 17:00 (drinking too little water all day, model simple-bd-woman-moody; 947 frames / 31.57s, silence 22.272–22.772s, mean −23.0 dB, max −4.1 dB, 0 black frames), to post 7 December at 09:00. During the build the Root.tsx registrations were once wiped and rebuilt with all 47 episodes.
- 2026-11-30: Episode #37 (lying down right after eating) finished at about 17:23 — v1 FINAL, Afaz QA-passed and self-approved (model simple-bd-woman-smile; 877 frames / 29.2s, silence 20.505–21.005s, mean −22.7 dB, max −4.0 dB, 0 black frames), to post 7 December at 13:00. The first render failed the gate at max −2.6 dB and the limiter's first pass made it louder (max 0.0 dB) and was discarded; the correct pass gave the final levels. Episode #38 (phone charging under the pillow) started.
- 2026-11-30, evening: Episode #38 v1 FINAL — Afaz QA-passed and self-approved (phone charging under the pillow, model simple-bd-man-glasses; 1040 frames / 34.7s, silence 0.5s at 24.17–24.67s, mean −23.3 dB, max −4.0 dB, 0 black frames; a duplicated fridge subtitle was fixed and a 0.72s music-bed silence was fixed), to post 7 December at 16:00 on Instagram and TikTok.
- 2026-11-30, evening: Episode #39 v1 FINAL — Afaz QA-passed and self-approved (food left uncovered, model simple-bd-woman-older; 917 frames / 30.6s, silence 0.5s at 20.54–21.04s, mean −23.0 dB, max −4.1 dB; the limiter was fixed from max −2.8 dB), to post 7 December at 19:30 on all platforms.
- 2026-11-30, evening: Episode #40 v1 FINAL — Afaz QA-passed and self-approved (mobile data left on while sleeping, model simple-bd-man-older-clean; 1053 frames / 35.1s, silence 0.5s at 24.24–24.74s, mean −23.2 dB, max −4.0 dB; a 1.17s dead tail was fixed), to post 7 December at 22:00 on Instagram and TikTok. Episode #41 started (checking the phone on waking).
- 2026-11-30, about 23:45: Episode #41 v1 FINAL — Afaz QA-passed and self-approved (waking up and checking the phone at once, model simple-bd-woman-smile; 1146 frames / 38.20s, mean −23.0 dB, max −4.1 dB, exactly one silence; sting-to-mistake window checked, no blank frame), to post 8 December at 09:00 on all platforms.
- 2026-11-30, about 23:30, to 2026-12-01, about 02:31: The blank-frame fault was found while building #41 and fixed — full audit found gaps in 12 episodes (#29–#40), all fixed and re-rendered, md5 values matching the fix notes, 0 blank frames, exactly one silence each; the 12 posting crons' md5 values were updated. Afaz checked #29's fix window himself (frames 115–117) and passed it.
- 2026-12-01, about 00:30: Episode #42 v1 FINAL — Afaz QA-passed and self-approved (leaving home without locking the door, model simple-bd-man-glasses; md5 `187a8644…`, 1185 frames / 39.51s, mean −22.9 dB, max −4.1 dB, exactly one silence 28.638–29.138s on both thresholds; sting-to-mistake frame 90 not blank; covers saved in `videos/`), to post 8 December at 13:00 on all platforms (IG offset 5267ms).
- 2026-12-01, about 01:38: Episode #43 v1 FINAL — Afaz QA-passed and self-approved (forgetting milk on the stove, model simple-bd-woman-young; 14 frames checked, exactly one silence 27.4–27.9s on both thresholds, mean −22.9 dB, max −4.0 dB, no blank frame, both covers matching), to post 8 December at 16:00 on Instagram and TikTok. Episode #44 started (going to the market without a bag).

## The relationship
- Nipun is Boss's named expert editor co-agent, created at Boss's direction. Boss sets the standard and the references; Nipun rebuilds to that standard and Afaz checks the full video, with sound, before presenting it to Boss.
- Boss keeps Nipun busy all the time through the system — the topic queue never empties, so while one video waits for approval he builds the next.
- Since about 20:01 on 2026-11-29, Afaz gives final approval on Nipun's videos himself — Boss only overlooks via the nightly update, so Nipun's work is never held up waiting for Boss.

## In common
- ভুল থেকে শেখা video content: daily short videos about everyday mistakes, starting with the salary story.

## Open threads
- [x] Facebook Page post of video 1 — published as a Reel on 2026-11-29 at 06:11.
- [x] Instagram Reel of video 1 — published on 2026-11-29 at 06:26.
- [x] Video 2 (OTP scam) v5 — approved by Boss on 2026-11-29 and posted as a Facebook Reel at 14:13 and a YouTube Short at 14:59.
- [x] Video 2 Instagram Reel — posted on 2026-11-29 at 18:15 on the new account @bhulthekeshikha.bd, Public and verified live.
- [ ] Video 3 (expired medicine) v4 — end card corrected to "পরের পর্ব: ঘুমের আগে ফোন", approved by Afaz himself on 2026-11-29 under the self-approval rule, scheduled to post 30 November at 19:30.
- [x] Video 4 (phone before sleep) v2 — approved by Boss on 2026-11-29 at about 19:54, to post 1 December at 10:00.
- [x] Video 5 (cheap charger left charging overnight) v2 — QA passed 2026-11-29 at about 19:40 (39.2s), approved by Boss at about 19:54, to post 1 December at 19:30.
- [ ] Video 6 (fan-light) — ready, approved by Afaz, to post 2 December in the morning.
- [ ] Video 7 — ready, approved by Afaz, to post 2 December in the evening.
- [ ] Video 8 — ready, approved by Afaz (blank-frame fix as v3), to post on 3 December in the morning.
- [ ] Video 9 — ready, approved by Afaz, to post 3 December in the evening.
- [ ] Video 12 (harsh words spoken in anger) — ready, to post 5 December at 10:00 everywhere.
- [ ] Video 13 (viewer's story) — ready, to post 5 December at 19:30 everywhere.
- [ ] Video 18 (things not put back in their place) — ready, to post 5 December at 13:00 on TikTok and YouTube only.
- [ ] Video 19 (phone at mealtime) — FINAL APPROVED by Afaz, v1 final, posting cron for 6 December at 13:00 on TikTok and YouTube only.
- [ ] Video 21 (comparing yourself with others) — ready, to post 6 December at 10:00 everywhere.
- [ ] Video 30 — v1 FINAL, to post 9 December at 19:30.
- [ ] Video 31 (gas stove left on) — v1 FINAL, to post 6 December at 09:00.
- [ ] Video 32 (fridge door) — build started 2026-11-30, slot 6 December at 13:00.
- [ ] Video 36 (drinking too little water all day) — v1 FINAL, to post 7 December at 09:00 on all platforms.
- [ ] Video 37 (lying down right after eating) — v1 FINAL, to post 7 December at 13:00 on all platforms.
- [ ] Video 38 (phone charging under the pillow) — v1 FINAL, to post 7 December at 16:00 on Instagram and TikTok.
- [ ] Video 39 (food left uncovered) — v1 FINAL, to post 7 December at 19:30 on all platforms.
- [ ] Video 40 (mobile data left on while sleeping) — v1 FINAL, to post 7 December at 22:00 on Instagram and TikTok.
- [ ] Video 41 (waking up and checking the phone at once) — v1 FINAL, to post 8 December at 09:00 on all platforms.
- [ ] Video 42 (leaving home without locking the door) — v1 FINAL, to post 8 December at 13:00 on all platforms.
- [ ] Video 43 (forgetting milk on the stove) — v1 FINAL, to post 8 December at 16:00 on Instagram and TikTok.
- [ ] Video 44 (going to the market without a bag) — started 2026-12-01.
- [ ] Afaz to check the remaining 11 fixed episodes' fix-windows himself before each episode's posting slot (the #29–#40 blank-frame recovery, finished 2026-12-01 at about 02:31; only #29's fix window checked so far).
- [ ] Daily videos for the ভুল থেকে শেখা page and channel — Facebook 3, YouTube 3, Instagram 5 and TikTok 5 per day, 09:00–23:00, from 30 November 2026; Nipun builds 5 a day from 1 December; each checked in full with sound before Afaz approves it; Afaz gives final approval himself; Nipun must never sit idle — the topic queue never empties.

## Strengthening
