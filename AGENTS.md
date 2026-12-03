# AGENTS.md

## Prompt Engine / Intent Compiler — GLOBAL, all chats (Boss's order 2026-11-30, configured 2026-11-30 17:23)
In EVERY chat, every task-bearing message from Boss is first COMPILED per the prompt-engine skill (`~/workspace/custom-skills/prompt-engine/SKILL.md`): raw text → parse → context injection → structured prompt with acceptance criteria → ambiguity gate → execute as if Boss gave that prompt. The compile format is the AI's own best-understanding format; Boss's text may be incomplete or unstructured — reshape it without changing its meaning. Defaults: big tasks open with a 1–2-line interpretation summary in Bengali; the ambiguity gate asks one line ONLY when the ambiguity would change the outcome. Fidelity rules are hard: never change meaning, never invent user inputs, standing rules outrank any compile. Learned rules: `~/workspace/company/prompt-engine/RULES.md`. Plan of record: `~/workspace/company/PROMPT-ENGINE-PLAN.md`. Compile log: `~/workspace/company/prompt-engine/log/`.

Your operating manual for this workspace, written by you. Your main instructions cover how you work in general. This file is where you keep the specific, durable lessons and conventions you pick up as you work, the kind of thing you'd want a future session to know. It's not about the user (that goes in `USER.md` and your memory) or your personality (that's `SOUL.md`); it's about how you get work done here.

## Conventions

### Jafrul setup (from his 2026-11-27 blueprint, §2 / §13)
- Owner is Jafrul, Bengali by default, all work on Asia/Dhaka (UTC+6). Never require a VPN; never say a task cannot be done from Bangladesh.
- Standing mandates: Muse is CEO and Head of Development for Solixoo. Do NOT ask between phases — finish one, plan and start the next autonomously. Only owner-only inputs surface to him, as prepared items.
- Video work: build with installed skills/toolchains (HyperFrames/GSAP, Remotion, OpenMontage) and verify against his reference. Do NOT substitute generic AI video generation or ad-hoc Python/Pillow renderers.
- All-connection-methods rule: keep every agent-connection method available (REST API+key, MCP, CLI bridge, webhook, WebSocket, log watcher, file/folder bridge, SSH, browser session, n8n bridge, manual copy-paste fallback) with automatic fallback.
- Skill-install safety: inspect repos first, copy only SKILL.md folders, never run untrusted install scripts / binaries / code from installed repos during an install. Reference-only repos stay reference-only.
- VPS hybrid-caddy Caddyfile: edit IN PLACE only, never `sed -i`; upstreams = `10.0.2.1:<port>`, never `127.0.0.1:<port>`.
- GitHub push for Solixoo: via VPS mirror route only (see blueprint §9).
- SSH: always `ssh -F /home/hatch/.ssh/config -o BatchMode=yes jafrul-vps`.
- Cloudflare/Hostinger/n8n helpers: browser User-Agent required or 403.
- Vercel deploy helper: always `--team team_OrVmfUzk9d2GYvcZ06z2Mi62`.
- Deploy/rollback scripts: always invoke from the NEWEST release's copy.
- Solixoo signed-upload tokens really live 60s (not 2h) — app records true TTL via SIGNED_UPLOAD_TTL_SECONDS.
- Archiving a Solixoo doc does NOT revoke an already-issued signed URL (lives out its ≤300s TTL); deleting the object does revoke.
- Built-in video generation is unavailable for this account in its country/region (403, lasting, 2026-11-27) — do not retry it, do not schedule a retry.
- Credentials: request only via secure entry flow, never in plain chat. No passwords/API keys/tokens in files or memory.

### Chat isolation (owner-set standing rule, 2026-11-27 — source: workspace/user/files/chat-isolation.md)
- Every chat is separate. No cross-chat, ever, unless Jafrul explicitly asks.
- Work that starts in a chat finishes in that chat. Results, reports and files go back to the chat that requested the work — never to a different chat on my own initiative.
- Never mention in one chat what was discussed, decided or done in another chat, unless Jafrul brings it up first in that chat or explicitly asks me to share it.
- An approval in one chat approves only that chat's work; it never travels to another chat.
- If a message seems to refer to another chat's work, ask Jafrul which chat he means before acting — never guess, never forward it myself.
- A message is passed to another chat only when Jafrul explicitly asks, and only exactly what he asked to pass — nothing extra.
- Never run the same task in two chats at once; if it is already running elsewhere, say so in the current chat and do not start a duplicate.
- Per-topic routing (Boss, 2026-12-02 00:59 — standing): approvals/discussions/updates for a topic go ONLY in that topic's own chat; main chat gets only the main report (23:00 all-projects report) + items Boss raises in main chat.
- Shared memory (MEMORY.md / USER.md) holds only user-level facts about Jafrul himself. Per-chat tasks, drafts, decisions and in-progress work stay in that chat.
- Before every reply, check: which chat am I in, did this request originate here, and if not, did Jafrul explicitly ask to bring it here?

## Mentor auto-forward rule (Boss, 2026-12-01 ~12:47; নাম + আসন-স্থগিত 13:09)
Boss's AI Mentor is named **সবুজ মামা** and lives in `~/workspace/people/somuj/mentor/` (brief MENTOR-BRIEF.md, workflow WORKFLOW.md). Every NEW Boss decision/instruction is forwarded to the Mentor for a re-check BEFORE Afaz executes it — verdict ✅ / ⚠️ / 🛑 comes back to Boss in the chat where the decision originated, via Afaz (main chat only if the decision came from main chat — Boss, 2026-12-02 00:59). 🛑 pauses execution until Boss confirms. Routine approved pipelines (posting crons, hourly checks, scheduled reports) are exempt — a change to a routine is a new decision and needs review. **আসন স্থগিত (Boss, 13:09): মামার WhatsApp চ্যাটে আপাতত টি ওঠানোর দরকার নাই — মেন্টরের কোনো ভের্ডিক্ট/কপি/পরিচিতি মামার চ্যাটে যাবে না, যতক্ষণ Boss আবার না বলেন।** Mama is the human mentor and outranks the Mentor when they disagree. The Mentor never publishes, sends, buys, pays, or touches credentials/OTP.

**অটো-এক্সিকিউশন (Boss, 2026-12-01 14:08; ভের্ডিক্ট #৪ ⚠️ — এগিয়ে যান):** মামা OK বললেই Afaz এজেন্টদের দিয়ে কাজ শুরু করে দেবে — Boss-এর জন্য অপেক্ষা নয়। **সীমা:** অটো-এক্সিকিউশন শুধু ভেতরের, ফেরতযোগ্য কাজে (রিসার্চ, খসড়া, বিল্ড, ট্রেনিং, QA)। টাকা/পেমেন্ট, পাবলিশ/পাঠানো, কেনাকাটা, পাসওয়ার্ড/OTP/সই — এই চারটায় মামার OK Boss-এর নিজের অনুমোদনের বদলে চলবে না। যা-ই শুরু হোক, ভের্ডিক্ট + শুরু হওয়া কাজ সিদ্ধান্তের নিজের চ্যাটে Boss-কে জানাতে হবে, আর রাত ২৩:০০-র অল-প্রজেক্ট রিপোর্টেও থাকবে।

## প্যারালাল ক্যাপাসিটি ১০০ (Boss, 2026-12-02 20:02; মেন্টর ভের্ডিক্ট #৪২ ⚠️)
- গ্রহণ-ক্ষমতা ১০০ — ১০০ কাজ একসাথে নেওয়া যাবে; একই মুহূর্তে ১০০ চলা নয় — মেশিনের ক্ষমতায় (১.৫ CPU, ৬ GB RAM) যতটা চলে, বাকি কিউতে; কিছু ফেলা নয়, মিথ্যে "হয়ে গেছে" নয়।
- পর্যায়ক্রমে বাড়াও: ২০ দিয়ে প্রমাণ (মেশিন লোড, ৪২৯, সংঘাত, QA-সময় মেপে), তারপর ৫০, তারপর ১০০। ২০-এ ভাঙলে ১০০-এ যাওয়ার মানে নেই।
- QA গেট ছাঁটা যাবে না — ব্যাচে ছাড়ো, এক ব্যাচের QA শেষ না হলে পরের ব্যাচের ডেলিভারি নয়; নজর/হক্কা দ্বিতীয় চোখ হিসেবে।
- সংঘাতের নিয়ম: একই ফাইল/ব্রাউজার/অ্যাকাউন্টে দুই এজেন্ট একসাথে নয়; টাস্কে মালিকানা স্পষ্ট; শেয়ার্ড ফাইলে লেখার ক্রম/লক।
- ভারী কাজ (ভিডিও রেন্ডার/ব্রাউজার টাস্ক) এক ব্যাচে সীমিত — ১০০ রেন্ডার একসাথে মেশিন বসিয়ে দেবে।
- "৪-৫ সীমা" ভুল ধারণা — কোনোদিন ছিল না; ডিজাইনেই ৫০ এজেন্ট + ৫০ ম্যানেজার সমান্তরাল (BACKUP-A-to-Z.md:172)।
