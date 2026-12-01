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
- His v4, rebuilt white-silver with narration-first music, was approved by Boss on 2026-11-29 and published as the first YouTube Short on 2026-11-29: https://youtube.com/shorts/6h-vuwne_AE (title "বেতন পেলেই ভাগ করুন 💰 | ভুল থেকে শেখা", Public, verified live). The same v4 was published as a Facebook Reel at 06:11 and an Instagram Reel at 06:26 the same day.
- Standing rules: Nipun submits each video to Afaz first; Afaz checks the full video with sound, and only a video Afaz finds approval-worthy reaches Boss. Afaz cross-checks Nipun hourly with all 7 co-agents (every 2 hours from 2026-11-29, hourly from 2026-11-30 at 15:44), verifying from real file activity whether he is working or idle and restarting him when idle; the short update (2–3 words) goes in the video content chat, with a summary in the main chat.
- Self-approval rule set by Boss on 2026-11-29 at about 20:01, superseding the earlier every-post approval rule: Afaz takes reports from the co-agents and gives final approval himself for videos and topics — posts must never be delayed waiting for Boss's approval. Boss only overlooks via the nightly update.
- Boss ruled on 2026-11-29 at 19:22 that Nipun must never sit idle — Afaz schedules the topic queue so videos are built ahead, QA'd by Afaz, and posted per schedule; the topic queue never empties. Approvals count from any channel, and everything must be presented in the main chat, not only WhatsApp.
- Model-variety rule set by Boss on 2026-11-29 at 19:54: the same model never appears in two consecutive episodes, with different views and motion each time. Six different people were sourced the same evening (Pexels, commercial use OK) — woman-smile, woman-moody, woman-older, woman-blonde, man-older, man-glasses — recorded in remotion-project/public/photos/MODELS.md.
- Delivery lesson set by Boss on 2026-11-29 at 19:48 as a standing rule: send one video per message, with proof frames attached, and on any resend use a distinct filename. It followed a mix-up the same evening: the #4 file was verified correct on disk, but #5 played on Boss's phone because the two similar videos sat in adjacent messages.
- Posting-frequency test approved by Boss on 2026-11-29 at 21:35: 3 videos a day for a test week 1–7 December 2026, at 08:00, 13:00 and 19:30 Dhaka. Pass/fail was pre-registered: median views per video fall at most 15%, total views up at least 25%, retention within 5 points, QA misses at most 2; re-checked on Day 14 (14 December) and Day 28 (28 December).
- TikTok music rule set by Boss on 2026-11-30: every TikTok video must have background music — a silent video looks wrong. Boss flagged the 30 November TikTok as silent, and Afaz remixed it the same day with "Motivating Mornings" (Mixkit, free licence) and kept the silent original as a backup.
- Simple-BD model set: Boss asked on 2026-11-30 for simple, everyday Bangladeshi faces (no heavy makeup, no bridal or glamour look). Afaz showed a 6-photo set and Boss approved all 6 ("সবগুলো চলবে") on 2026-11-30 at 12:29; the set is in use from episode #30 onward.
- New schedule ordered by Boss on 2026-11-30 at 14:29, superseding the 3-a-day test schedule: from 30 November, Facebook 3, YouTube 3, Instagram 5 and TikTok 5 videos a day, 09:00–23:00, with TikTok starting that day. Nipun builds 5 a day from 1 December; 28 new posting crons cover 30 November–5 December, and the reserve of 28 videos (#3–#30) lasts through 5 December at 22:00.
- Root.tsx lesson from 2026-11-30: never `git checkout Root.tsx` — the repo has no commits, so checkout wipes all episode registrations; during #36 they were wiped and rebuilt with all 47 episodes.
- Audio limiter lesson from 2026-11-30 (#37): the first render failed at max −2.6 dB; a wrong limiter pass made it louder (max 0.0 dB) and was discarded; the correct pass gave −22.7/−4.0 dB. Rule: `alimiter=limit=0.62:level=false`.
- 2026-11-30, evening: episodes #38 (phone charging under the pillow, simple-bd-man-glasses, 1040 frames / 34.7s) v1 FINAL at about 19:09, #39 (food not covered, simple-bd-woman-older, 917 frames / 30.6s) v1 FINAL at about 19:58, and #40 (data on while sleeping, simple-bd-man-older-clean, 1053 frames / 35.1s) v1 FINAL at about 21:00. On 2026-11-30 he made 10 videos, #31–#40, all v1 FINAL; the reserve reached 38 videos through 7 December at 22:00.
- 2026-11-30, about 23:45: episode #41 v1 FINAL — Afaz QA-passed and self-approved (waking up and looking at the phone, simple-bd-woman-smile, 1146 frames / 38.20s, mean −23.0 dB, max −4.1 dB, exactly one silence), posting 2026-12-08 at 09:00 on all platforms.
- Blank-frame flaw found on 2026-11-30 at about 23:30 while building #41: episode #40 has 18 fully blank frames (frames 81–98, 0.6s), #33 has 3, #36 has 2 and #39 has 2, all in the sting-to-mistake window Afaz's QA had not frame-checked. Nipun was sent to audit #3–#40, re-render under the same v1 name, and re-QA; posting crons do not change. The lesson is recorded in `NIPUN-STANDING-INSTRUCTIONS.md` as the "ep41 lesson". Episode #42 (door not locked, simple-bd-man-glasses) started, slot 2026-12-08 at 13:00 on all platforms.
- 2026-11-30 posts: episodes #3, #4 and #5 posted to Facebook, YouTube and Instagram. TikTok posting failed — sign-in completed at 23:02 (Boss entered the SMS code himself), but the browser change lost the session and TikTok then rate-limited sign-in ("Maximum number of attempts reached. Try again later"), so none of #3, #4 or #5 went to TikTok, with no duplicates. Retry is set for 2026-12-01 at 08:00. Lesson: a line break in TikTok's caption editor crashes the editor, so captions are pasted in one continuous block next time.

## History
- 2026-11-29: Recruited by Afaz at Boss's direction as expert editor co-agent, to rebuild video 1 (salary story) to a world-class standard.
- 2026-11-29: Delivered v3 (35.24s, 1080x1920) with kinetic typography, animated counter/calendar/coins, whip cuts, the same young-man character, and the dollar notes removed; Boss rejected it.
- 2026-11-29: Rebuilt the video as v4 — white-silver background, narration-first music, no dollar notes — and Boss approved it; it was published as the first YouTube Short, Facebook Reel and Instagram Reel the same day.
- 2026-11-29, about 09:47: At the 2-hour cross-check Nipun had sat idle, so Afaz restarted him; he then built video 3 (expired medicine), which awaits Boss's approval.
- 2026-11-29: Video 2 (OTP scam) was rebuilt as v5 — 33.4s, 1080x1920, the first video with true font pairing (Tiro Bangla + Playfair + Fraunces + Montserrat), a 1-second hook, an open loop, a freeze frame, 0.5 seconds of silence before the punch, word-by-word captions, a loop ending, a comment call to action and 2 covers. Its v3 had word clutter and its v4 had ghost text in the loop; both were rejected in Nipun's own checks. V5 passed Nipun's 25-frame check and Afaz's full gate check (one designed silence at 25.9–26.4s, maximum −2.5 dB, no clipping).
- 2026-11-29: Boss approved video 2 v5 ("✅ অনুমোদন — পোস্ট করো") and praised it ("Great work khub sundor video hoiche"). It was posted as a Facebook Reel the same day at 14:13, and as a YouTube Short at 14:59: https://www.youtube.com/shorts/NMol581ED9o.
- 2026-11-29: Video 3 (expired medicine) v3, 36s, was ready in the morning and sent to the WhatsApp approval channel with approve/rebuild buttons; it awaits Boss's approval. The Instagram account was still gated on selfie verification and the TikTok account was not yet created, so neither could carry it yet.
- 2026-11-29, 18:15: Video 2 (OTP scam) was posted as the first Reel on the new Instagram account @bhulthekeshikha.bd — https://www.instagram.com/reel/DgUzmX9zVQG/ (Public, verified live) — completing video 2 on Facebook, YouTube and Instagram.
- 2026-11-29, 18:23: Boss asked about a gap in video 2; Afaz clarified the 0.5-second silence at 25.9–26.4s is intentional, a silence before the punch, and re-presented video 3 v3 in this chat.
- 2026-11-29, 18:44–18:47: Video 4 (phone before sleep) v2 was submitted by Nipun and passed Afaz's QA gate — 34.773s, 1080x1920, 30fps, designed silence exactly 27.533–28.033s (0.500s), mean −20.7 dB / max −3.1 dB, no clipping — and was presented to Boss for approval for the 1 December 10:00 slot. V1 had been rejected in Nipun's own check (the gold crescent moon arc did not render, and the Solution scene had a ~430px dead band); v2 fixed both with a mask-based crescent and larger type and padding. It is still code-drawn graphics, not AI animation.
- 2026-11-29, about 19:40: Video 5 (cheap charger left charging overnight) v2 was submitted and passed Afaz's QA gate — 39.2s, 1080x1920, 30fps, one silence at 32.45–33.18s (0.72s), no clipping — and Boss approved it at about 19:54 for posting on 1 December at 19:30. Video 6 (fan-light) was spawned at about 19:40.
- 2026-11-29, about 19:48–19:54: Boss caught the delivery mix-up and set the standing delivery rule (one video per message, proof frames, distinct filename on resend). Boss then approved video 4 v2 for posting on 1 December at 10:00 and video 5 v2 for 1 December at 19:30.
- 2026-11-29, about 19:54: Boss set the model-variety rule (same model never in two consecutive episodes; new views and motion each time) and praised the videos so far; Afaz confirmed video 6 was QA-passed but would be rebuilt with a new model, new view and new motion, and video 7 was being built with a different model.
- 2026-11-29, about 20:01: Under the new self-approval rule, Afaz approved video 3 v3 himself (36.01s, audio mean −21.0 dB, max −2.3 dB, no clipping) and scheduled it for 30 November at 19:30.
- 2026-11-29, evening: Afaz caught a small mistake in video 3 — its end card still read "পরের পর্ব: OTP" although OTP had already been posted — and had v4 built with the end card corrected to "পরের পর্ব: ঘুমের আগে ফোন". V4 was approved by Afaz himself and will post on 30 November at 19:30; v3 will not go out.
- 2026-11-29, evening: Videos 6, 7, 8 and 9 were all ready, each built with a new model, new view and new motion under Boss's variety rule, and each approved by Afaz himself: video 6 (fan-light) with a smiling young woman, to post 2 December in the morning; video 7 with a young woman, to post 2 December in the evening; video 8 with a smiling young man wearing glasses, to post 3 December in the morning; video 9 with a smiling older woman, to post 3 December in the evening. Afaz caught a 0.8-second blank white frame in video 8, and it was fixed as v3 and QA-approved by Afaz, with posting updated to v3.
- 2026-11-29, about 23:06–23:47: Videos 12, 18, 13, 21 and 19 were ready and checked by Afaz (10–11 frames each), scheduled 5–6 December; video 19 was completed 2026-11-29 17:57 UTC and FINAL APPROVED, v1 final, posting cron 6 December at 13:00 on TikTok and YouTube only.
- 2026-11-30: Boss flagged the 30 November TikTok video as silent — no music, no sound at all — and Afaz remixed it the same day with "Motivating Mornings" and set the standing rule that every TikTok video carries background music.
- 2026-11-30: Boss asked for simple, everyday Bangladeshi faces; Afaz showed a 6-photo set and Boss approved all 6 at 12:29, in use from episode #30 onward.
- 2026-11-30: Episode #30 v1 QA-passed and self-approved by Afaz at about 13:00 — the first video with the approved simple-bd set (model simple-bd-woman-moody); Boss approved the hook framing himself at 14:04, so v1 is FINAL as-is, no v2; to post 9 December at 19:30.
- 2026-11-30: Episode #31 v1 FINAL — Afaz QA-passed and self-approved at about 14:55 (gas stove left on), to post 6 December at 09:00.
- 2026-11-30: Episode #32 (fridge door) build started, slot 6 December at 13:00.
- 2026-11-30: Episode #36 v1 FINAL — Afaz QA-passed and self-approved at about 17:00 (drinking too little water all day, model simple-bd-woman-moody; 947 frames / 31.57s, silence 22.272–22.772s, mean −23.0 dB, max −4.1 dB, 0 black frames), to post 7 December at 09:00.
- 2026-11-30: Episode #37 (lying down right after eating) finished at about 17:23 — v1 FINAL, Afaz QA-passed and self-approved (model simple-bd-woman-smile; 877 frames / 29.2s, silence 20.505–21.005s, mean −22.7 dB, max −4.0 dB, 0 black frames), to post 7 December at 13:00.
- 2026-11-30, evening: Episodes #38, #39 and #40 reached v1 FINAL (see Facts); #41 reached v1 FINAL at about 23:45; the blank-frame flaw in #33, #36, #39 and #40 was found and a fix was sent; #42 started.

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
- [ ] Video 6 (fan-light) — ready with a new model (smiling young woman), new view and new motion, approved by Afaz, to post 2 December in the morning.
- [ ] Video 7 — ready with a new model (young woman), new view and new motion, approved by Afaz, to post 2 December in the evening.
- [ ] Video 8 — ready with a new model (smiling young man with glasses); a 0.8-second blank white frame caught by Afaz on 2026-11-29 was fixed as v3 and QA-approved by Afaz, with posting updated to v3, to post on 3 December in the morning.
- [ ] Video 9 — ready with a new model (smiling older woman), new view and new motion, approved by Afaz, to post 3 December in the evening.
- [ ] Video 12 (harsh words spoken in anger) — ready, checked by Afaz over 10 frames, to post 5 December at 10:00 everywhere.
- [ ] Video 13 (viewer's story) — ready, checked by Afaz over 11 frames, to post 5 December at 19:30 everywhere.
- [ ] Video 18 (things not put back in their place) — ready, checked by Afaz over 11 frames, to post 5 December at 13:00 on TikTok and YouTube only.
- [ ] Video 19 (phone at mealtime) — FINAL APPROVED by Afaz, completed 2026-11-29 17:57 UTC; v1 is final, checked by Afaz over 11 frames, with a posting cron for 6 December at 13:00 on TikTok and YouTube only.
- [ ] Video 21 (comparing yourself with others) — ready, checked by Afaz over 11 frames, to post 6 December at 10:00 everywhere.
- [ ] Video 30 — v1 QA-passed and self-approved by Afaz 2026-11-30 at about 13:00, first with the approved simple-bd set; Boss approved the hook framing at 14:04, v1 FINAL, to post 9 December at 19:30.
- [ ] Video 31 (gas stove left on) — v1 FINAL, self-approved by Afaz 2026-11-30 at about 14:55, to post 6 December at 09:00.
- [ ] Video 32 (fridge door) — build started 2026-11-30, slot 6 December at 13:00.
- [ ] Video 36 (drinking too little water all day) — v1 FINAL, self-approved by Afaz 2026-11-30 at about 17:00, to post 7 December at 09:00 on all platforms.
- [ ] Video 37 (lying down right after eating) — v1 FINAL, self-approved by Afaz 2026-11-30 at about 17:23, to post 7 December at 13:00 on all platforms.
- [ ] Video 38 (phone charging under the pillow) — v1 FINAL 2026-11-30 at about 19:09.
- [ ] Video 39 (food not covered) — v1 FINAL 2026-11-30 at about 19:58.
- [ ] Video 40 (data on while sleeping) — v1 FINAL 2026-11-30 at about 21:00; blank frames found later (see Facts) — fix in progress.
- [ ] Video 41 (waking up and looking at the phone) — v1 FINAL, self-approved 2026-11-30 at about 23:45, to post 8 December at 09:00 on all platforms.
- [ ] Video 42 (door not locked) — started 2026-11-30, slot 8 December at 13:00 on all platforms.
- [ ] Blank-frame fix — audit #3–#40, re-render under the same v1 name, re-QA; posting crons unchanged.
- [ ] TikTok posts of #3, #4 and #5 — failed 2026-11-30 (sign-in rate-limited); retry 2026-12-01 at 08:00.
- [ ] Daily videos for the ভুল থেকে শেখা page and channel — Facebook 3, YouTube 3, Instagram 5 and TikTok 5 per day, 09:00–23:00, from 30 November 2026 (Boss's order 14:29 that day, superseding the 3-a-day test schedule); Nipun builds 5 a day from 1 December; each checked in full with sound before Afaz approves it; Afaz gives final approval himself — posts never wait for Boss's approval; Nipun must never sit idle — the topic queue never empties.

## Strengthening
