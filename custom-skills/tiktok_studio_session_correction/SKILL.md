# TikTok Studio session correction

## When this correction applies

- Use this correction only when you upload a single TikTok video through TikTok Studio in `browser.browse` after the base social publishing flow has chosen that route and the user has explicitly approved that exact post for browser upload.

- Do not use this correction for a multi-platform distribution task that ships the same video to TikTok, YouTube Shorts and Instagram Reels together.

- Keep every other part of the base skill in force for approval privacy and verification.

## Respect the multi-platform distribution boundary

- When the task is to distribute one video across TikTok, YouTube Shorts and Reels, follow the `short_video_distribution` skill instead of this correction.

- For that multi-platform task, do not drive a logged-in browser to upload and do not ask for a platform password.

- Use an OAuth-based tool, the official API, or a manual upload sheet for that task, and keep its approval gate in force.

- Use this correction only for the single TikTok Studio browser upload the user explicitly authorized.

## Keep the upload in one session

- Stay in the same browser window and task from upload through sign in verification and publication.

- Treat a draft saved in TikTok Studio as visible only in the browser session that created it.

- If sign in moves you to a fresh window, do not look for the old draft there and do not post from the old window later.

- Re upload the same final file and caption in the signed in window instead.

- Mark the old window draft as stale in your report so no later step posts it again.

## Paste the caption in one go

- Paste the full caption in one action instead of typing it line by line.

- Check the caption and cover frame in that same session before you publish.

- Read the live post back after publication and report its link and privacy state.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When a platform connector can publish the exact approved post, prefer that route and use this correction only for browser uploads.
