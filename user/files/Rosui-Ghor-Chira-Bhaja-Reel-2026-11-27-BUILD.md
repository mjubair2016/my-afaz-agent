# রসুই ঘর — ঘরোয়া চিড়া ভাজা · Reel build notes
Date: 2026-11-27 (Asia/Dhaka) · Built with FFmpeg 8.1.2 (local edit, NOT AI video generation)

## File
- Video: `Rosui-Ghor-Chira-Bhaja-Reel-2026-11-27.mp4` (same folder)
- Verified: 1080×1920 (9:16 vertical, Reels/Facebook), H.264, 30 fps, 14.5 s, 435 frames, 4.5 MB, `faststart` on.
- Silent (no music/voiceover added — no licensed audio source was supplied).

## What it is
A Ken Burns slideshow cut from Jafrul's own 4 photos — no generated imagery, no invented
price/phone/weight (none of those are legible in the photos, so none were added).
Order: WA0005 standing pack → WA0003 two packs → WA0001 flat pack → WA0004 close-up label.
Each photo 4 s with a slow zoom (1.00→~1.10) and 0.5 s crossfade; blurred-fill background
so the whole pack stays visible in 9:16. Label text in every shot is his own packaging:
"রসুই ঘর / ঘরোয়া চিড়া ভাজা / - প্রকৃতির উপহার, ঘরের স্বাদ -".

## Verification done
- `ffprobe`: 1080×1920, h264, 30/1 fps, duration 14.500000, 435 frames.
- Frames extracted at 2 s, 5.5 s, 9 s, 13 s and visually checked: full pack visible,
  label legible in all four shots, no cropping of the product, no distortion.

## Why this way
- Built-in AI video generation is unavailable for this account in its region (403, lasting)
  — it was NOT retried.
- His standing video rule: build with the installed professional toolchain and verify
  against the reference. Per the installed `video-editing` skill: "Edit, don't generate.
  FFmpeg is the backbone" and 9:16 / 1080×1920 for TikTok/Reels. This follows that.

## Suggested Facebook caption (Bengali, only label facts)
> রসুই ঘর — ঘরোয়া চিড়া ভাজা 🌿
> প্রকৃতির উপহার, ঘরের স্বাদ।

## 1:1 feed version (added 2026-11-27 evening, Asia/Dhaka)
- File: `Rosui-Ghor-Chira-Bhaja-Reel-2026-11-27-1x1.mp4` — verified 1080×1080 (1:1), H.264, 30 fps, 14.5 s, 1.7 MB, `faststart` on.
- Made from the 9:16 reel with FFmpeg (no crop of the product: foreground scaled to fit, blurred-fill background). Frames at 2 s and 9 s visually checked: full pack visible, label legible.
- Still silent, still no price/weight/phone/order text — none supplied.

## To change it, tell Muse
- Add music / voiceover (supply the audio, or say which track), add price / weight /
  phone / order link (supply the exact text — it is not in the photos), change order
  or length, or make a 1:1 (1080×1080) feed version. Re-render command is reproducible
  from the clip files in /tmp/rosui-reel (c1–c4.mp4) — ask for a re-cut, not a new shoot.
