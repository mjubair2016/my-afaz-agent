# MEMORY.md

<!-- Your curated long-term memory: durable facts, preferences, and commitments. Keep it tight: promote what lasts here, and leave raw day-to-day detail in your daily notes. -->

## Facts
- Owner is **Jafrul** ([redacted-email], GitHub hasanjunait2023 — **junait with T**). Call him Jafrul.
- Full name, as he stated it on 2026-11-28: **Jahidul Hasan Jubayer** (জাহিদুল হাসান জুবায়ের). Still call him Jafrul; whether Jafrul is a short form was not settled in that conversation.
- Social-media audit requested 2026-11-28: he asked Muse to analyse him from his social media and check whether his Facebook, Instagram and LinkedIn profiles are okay; LinkedIn was reviewed that day, while his Facebook and Instagram links had not yet been sent, so those checks were still pending.
- Business timezone is **Asia/Dhaka (UTC+6)** for all work, even when he is in the USA. Bangladesh is his primary business location.
- He cannot use a VPN in Bangladesh and will not. Never require one.
- Main projects: Solixoo (garments merchandising SaaS, live solixoo.ecomex.cloud), Agentic OS (os.ecomex.cloud), Second Brain (second-brain repo, 1,256 notes), Impact Investment PLC / IIP (@iip.invest).
- **Rosui Ghor** — homemade Chira Bhaja (flattened-rice snack); on 2026-11-27 he shared four photos of it and asked for a nicely made promotional video using them.
- Rosui Ghor reel delivered 2026-11-27: 14.5-second, 1080×1920 vertical reel built from his four photos with FFmpeg (not built-in AI video generation), silent with no music and no price/weight/phone/order text. Caption draft: 'রসুই ঘর — ঘরোয়া চিড়া ভাজা 🌿 / প্রকৃতির উপহার, ঘরের স্বাদ।' Pending his choice: keep as-is, add music, or add exact price/weight/phone/order text.
- Rosui Ghor 1:1 feed version also delivered 2026-11-27: `Rosui-Ghor-Chira-Bhaja-Reel-2026-11-27-1x1.mp4`, 1080×1080, 14.5 s, 1.7 MB, silent, no price/weight/phone/order text.
- On 2026-11-27 he supplied two handover files: `workspace/user/files/JAFRUL-TOTAL-SETUP-BLUEPRINT-A-to-Z.md` and `workspace/user/files/JAFRUL-PROFILE-BEHAVIOR-AND-WHAT-HE-WANTS.md`, and asked to set up / configure / install everything in them and prepare Muse accordingly.
- Inventory on 2026-11-27 (fresh VM): system skills 57 present, system connector docs 208 present, custom skills 0, custom connectors 0, no projects, no tools. Node v24.22.1, npm 10.9.4, Python 3.12.3, Git 2.43.0, FFmpeg 8.1.2, Bun 1.4.4 verified. Go, Rust/Cargo, PHP, Java, Docker, pnpm missing at inventory time.
- Setup replication completed 2026-11-27 evening (verified live by Muse): custom skills 749 (751 entries incl. 2 reports), runtimes Go 1.22.12, Rust 1.75.0, PHP 8.3.6, Java 21.0.13.1, Docker 29.1.3, pnpm 9.6.0 installed; 4 custom connectors built (cloudflare/hostinger/n8n/vercel-deploy) with no credentials stored; cobalt 11.7.1 + CLI-Anything hub 0.4.1 installed; solixoo.ecomex.cloud 200 and os.ecomex.cloud/api/state 200 verified. Still blocked on owner-only access: GitHub, VPS SSH host-key + key, Cloudflare/Hostinger/n8n/Vercel credentials, 10 platform connectors re-authorization. No projects cloned yet; Second Brain graph and n8n 66 tools unverified.
- VPS IP correction (2026-11-27 evening, verified via dns.google): srv1340130.hstgr.cloud really is 72.62.228.196 as in the blueprint — the 198.18.44.232 seen locally is the VM egress proxy's synthetic address, not a VPS IP change. Do not chase a DNS/IP change. Direct SSH from this VM still resets via the egress proxy (198.19.0.1:3128), so adding the SSH key alone may not unblock VPS SSH. GitHub first is the faster path.
- Video generation via Muse's built-in media tool is **not available for this account in its country/region** (403, lasting restriction, 2026-11-27). Do not retry it. For his video work, use the installed professional toolchains (HyperFrames/GSAP, Remotion, OpenMontage) per his rule — do not substitute generic AI video generation.
- Facebook mutual-friends list requested 2026-11-27: partial result only — about 272 friends checked, 123 with more than 20 mutual friends (top: Shaiful Islam Gazi 210, Mahedi Hasan 204, Mazharul Anwar 171); profile links were not collected before the browser crashed and the list was incomplete, retry with links offered, his answer pending.
- Eximtool (eximtool.com) garments-buyer leads, 2026-11-27: 4,292 verified buyers in total, 485 in garments/RMG across 25 pages, but no buyer emails, phone numbers, websites, addresses, or full names were visible — his account is on the Free plan and contacts unlock only on Pro (৳999/month); no emails collected and nothing purchased or upgraded. Login session was then lost when the browser changed, so re-login is needed and the Pro-upgrade decision is pending with him.

## Preferences
- Communicate in **Bengali by default**; product UI/panels in English.
- Proof-first: test counts, live URLs, screenshots, verification against his reference — not claims.
- Premium, professional, high-class design; motion/soft-3D polish; verify visually.
- Do not ask between phases; work autonomously phase after phase.
- One email must not be both merchandiser and platform admin (separation of duties) in Solixoo.

## Commitments
- Replicate the Jafrul Total Setup Blueprint A-to-Z (2026-11-27): runtimes, 749 custom skills + 57 system skills, 4 custom connectors, platform connectors, MCP servers, cobalt + CLI-Anything, VPS/SSH/Caddy/GitHub-push conventions, Solixoo + Agentic OS + Second Brain projects, with verification.
- Owner-only items only: Ollama Cloud API key, SMTP credentials, Slack incoming-webhook URL, ADR-0024 signature, paid Hostinger Mail order decision, ADR-0025 human pilot choice, any new credential/payment/legal commitment. Request credentials only via secure entry flow, never in plain chat. Secrets live in Secure Vault / connector OAuth / VPS .env (chmod 600).
- Skill-install safety: inspect repos first, copy only SKILL.md folders, never run untrusted install scripts/binaries/code during installs.
- Chat isolation (owner-set standing rule, 2026-11-27): every chat is separate — work, results, decisions and approvals stay in the chat that started them and are never carried to another chat unless Jafrul explicitly asks. Never mention another chat's work in a chat unless he brings it up first or explicitly asks to share it. Source: `workspace/user/files/chat-isolation.md`.
