# GitHub-এ Total System Backup — প্ল্যান

**Boss-এর নির্দেশ, ৩০ নভেম্বর ২০২৬ ~২১:৪১। প্রথমে প্ল্যান — push পরে, Boss-এর সিদ্ধান্তের পর।**

## ১. উদ্দেশ্য

- আফাজের **total system** (কোনো প্রজেক্ট নয় — পুরো সিস্টেম) GitHub-এ **private repository** হিসেবে backup।
- যেকোনো সময় restore করা যাবে — আফাজ হোক বা অন্য কোনো এজেন্ট হোক।
- ভবিষ্যতে ব্যবহারযোগ্য হতে হবে।

## ২. যাচাই করা বর্তমান অবস্থা (৩০ নভে ২১:৪২)

- **GitHub কানেক্টর connected, authenticated** — অ্যাকাউন্ট **mjubair2016** (নতুন অ্যাকাউন্ট, তৈরি ৩০ নভে ২০২৬), public repo ০টা। MCP-তে `create_repository` + `push_files` আছে।
- **সতর্কতা:** solixoo-র repo আছে **hasanjunait2023** অ্যাকাউন্টে — ওই অ্যাকাউন্টে GitHub App install / repo selection এখনো বাকি। Backup repo-র জন্য mjubair2016-ই এখনই ব্যবহারযোগ্য (সিদ্ধান্ত Boss-এর — §৭)।
- **Workspace: ৪.১ GB, ৯৮,৬৩৪ ফাইল**, কোনো `.git` নেই (আগে কখনো git হয়নি)।
- **সংবেদনশীল ফাইল পাওয়া গেছে:** `tools/cobalt/api/.env` (আসল .env) + cloudflare স্কিলের `secrets-store` রেফারেন্স — সব বাদ যাবে।
- বড় ভাগ: `daily-mistakes-content/` ১.৪ GB (ভিডিও ৪৯৪ MB), `tools/` ১.২ GB (বাইনারি), `ts-spaces/` ৩৬৯ MB, `radiant-sourcing/` ১৯০ MB, `custom-skills/` ১৫৩ MB, `your_files/` ১১২ MB (ভয়েস নোট)।

## ৩. রেপো

- **নাম (প্রস্তাব):** `afaz-total-system` — Boss চূড়ান্ত করবেন।
- **অ্যাকাউন্ট:** mjubair2016 (প্রস্তাব) — **private, শুরু থেকেই private, কখনো public নয়।**
- **Branch:** main। **Collaborator:** শুধু Boss (owner) — আর কেউ নয়।
- **বিবরণ:** "Afaz — total system backup (private). Text system only, no secrets, no media."

## ৪. কী যাবে, কী যাবে না

### যাবে (টেক্সট সিস্টেম)

- `custom-skills/` — শুধু SKILL.md + ডক (install নিয়ম অনুযায়ী; কোনো স্ক্রিপ্ট/বাইনারি নয়)
- `system/` ডক — Powerhouse, Production House, router, QA, doctrine; `AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md`
- `idea-box/` — সব আইডিয়া ফাইল
- সব প্রজেক্টের প্ল্যান/গবেষণা/ব্রিফ (টেক্সট): content-giants, daily-mistakes-content (টেক্সট), trading, icp, radiant-sourcing (প্ল্যান/ডক), mafar, property-preservation, radiant-events, daughters (সিস্টেম/প্ল্যান — ছবি নয়), people/somuj (প্ল্যান — প্রাইভেট নোট নয়)
- `goals/` + cron সংজ্ঞা + connector ডক (credential ছাড়া)

### যাবে না (কঠোর বাদ)

- **সব secret:** `.env`, `*.pem`, `*.key`, টোকেন, পাসওয়ার্ড, API key, OTP
- **SSH key, VPS .env**
- **Radiant বায়ার ইমেইল লিস্ট** (`BUYER-LIST.csv`, `Verified-Buyer-Emails-*.xlsx`) — গোপনীয়, কখনো নয়
- **ফোন নম্বর (+880…), ইমেইল ঠিকানা**
- **মেয়েদের ছবি + পরিবারের প্রাইভেট জিনিস, সোমুজ মামার প্রাইভেট নোট**
- **ভিডিও (৪৯৪ MB), ভয়েস নোট (mp3), `media_library/` ছবি** — মিডিয়া backup-এর বাইরে
- **`tools/` (১.২ GB বাইনারি — reinstall করা যায়), `ts-spaces/` + `space-versions/` বিল্ড আউটপুট, `node_modules/`, cache**
- **কারণ:** ৪.১ GB পুরোটা push করা যাবে না — GitHub-এ ১০০ MB-র বেশি এক ফাইল ব্লক হয়, বড় repo সমস্যা হয়। **Backup হবে টেক্সট সিস্টেমটুকু।**

## ৫. নিরাপত্তা (সবচেয়ে জরুরি)

1. **Staging-copy পদ্ধতি:** `~/workspace`-এ সরাসরি `git init` নয় — অন্তর্ভুক্ত ফাইলগুলো আলাদা staging ফোল্ডারে কপি, সেখানে অডিট, তারপর push। ভুল করে বাদ-ফাইল ঢোকার ঝুঁকি শূন্যের কাছে।
2. **Allowlist:** কী যাবে তার তালিকা — বাদ-তালিকা নয়। তালিকার বাইরে কিছু যাবে না।
3. **Pre-push স্ক্যান:** API key, টোকেন, +880 নম্বর, ইমেইল, password খুঁজে দেখা; GitHub-এর **secret scanning + push protection** চালু করা।
4. **History-তে secret গেলে:** শুধু ফাইল মুছলেই হবে না — secret rotate + history purge (filter-repo) করতে হবে।
5. **Private + 2FA:** repo private থাকবে; Boss GitHub অ্যাকাউন্টে 2FA চালু আছে কি না — জানাতে হবে।
6. **Commit:** তারিখসহ কমিট, main-এ force-push নয়।
7. **যাচাই:** push-এর পর নতুন করে clone করে ফাইল-সংখ্যা + স্ক্যান মিলিয়ে দেখা।

## ৬. ধাপ (অনুমোদনের পর)

1. Boss সিদ্ধান্ত দেন (§৭)।
2. আফাজ staging copy বানায় + অডিট রিপোর্ট (কী যাচ্ছে, কী বাদ, সাইজ)।
3. ফাইল-তালিকা Boss-কে দেখিয়ে চূড়ান্ত হ্যাঁ।
4. Private repo তৈরি + প্রথম push।
5. Fresh clone করে যাচাই (ফাইল-সংখ্যা, secret স্ক্যান, README)।
6. সাপ্তাহিক sync cron (Notion backup-এর মতো) + মাসে একবার restore টেস্ট।
7. Repo-র ভেতরে README: কী আছে, কী নেই, restore কীভাবে।

## ৭. Boss-এর সিদ্ধান্ত (৩টা)

1. **Repo নাম:** `afaz-total-system` ঠিক আছে, না অন্য নাম?
2. **অ্যাকাউন্ট:** mjubair2016 (এখনই হবে) না hasanjunait2023 (App install লাগবে, দেরি হবে)?
3. **বাদ-তালিকা (§৪) ঠিক আছে?** বিশেষ করে বায়ার লিস্ট + মেয়েদের ছবি বাদ — ঠিক?

## ৮. সীমা (সৎ কথা)

- এটা **টেক্সট-সিস্টেমের backup** — ভিডিও/ছবি/ভয়েস নোট এর মধ্যে নেই। মিডিয়ার backup আলাদা ভাবতে হবে (পরে)।
- GitHub free private repo-তে সাইজ সীমা আছে — staging সাইজ দেখে প্রয়োজনে ভাগ করা হবে।
- Restore মানে ফাইল ফিরে পাওয়া — চলমান cron/agent-এর live state নিজে থেকে ফিরবে না, সেটা আলাদা সেটআপ লাগবে।
