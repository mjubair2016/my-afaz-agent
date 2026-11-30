---
name: ffmpeg-local
description: Use the locally installed FFmpeg binary for all video/audio transcoding, probing, frame extraction and filtering. The FFmpeg source repo is NOT cloned — this wrapper points at the system binary only.
---

# FFmpeg (local binary)

- **Binary:** `/usr/bin/ffmpeg` — version **8.1.2** (verified 2026-11-27), plus `ffprobe` at `/usr/bin/ffprobe`.
- **Source repo `FFmpeg/FFmpeg` is NOT cloned.** There is no reason to build FFmpeg from source here; use the system binary.
- **Never** download or run FFmpeg builds, scripts, or binaries from the repo or the internet during a task — use the installed binary.

## Common uses

- Probe: `ffprobe -v error -show_format -show_streams <file>`
- Transcode: `ffmpeg -i in.mp4 -c:v libx264 -crf 18 -c:a aac out.mp4`
- Extract frames: `ffmpeg -i in.mp4 -vf fps=1 frame-%03d.png`
- Extract audio: `ffmpeg -i in.mp4 -vn -c:a libmp3lame audio.mp3`
- Trim: `ffmpeg -ss 00:00:05 -to 00:00:15 -i in.mp4 -c copy out.mp4`

## Related installed skills

- `openmontage-ffmpeg` — FFmpeg workflows inside OpenMontage
- `remotion-*` — Remotion rendering (uses FFmpeg under the hood)
- `voicestudio`, `elevenlabs-*` — audio/voice pipelines that feed FFmpeg
