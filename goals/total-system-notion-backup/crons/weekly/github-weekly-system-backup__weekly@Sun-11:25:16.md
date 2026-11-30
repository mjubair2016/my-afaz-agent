---
id: github-weekly-system-backup
title: GitHub সাপ্তাহিক সিস্টেম ব্যাকআপ — প্রতি রবিবার ১০:৩০
enabled: true
owner: goal:total-system-notion-backup
mode: task
schedule:
  kind: weekly
  timezone: Asia/Dhaka
  time: 11:25:16
  dow: [Sun]
timeout_secs: 3600
delivery:
  - chat_id: f4445930-89f7-43b0-8320-df35485f0da3
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"f4445930-89f7-43b0-8320-df35485f0da3","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
প্রতি রবিবার সকালে Afaz-এর total system ব্যাকআপ রেপো (GitHub mjubair2016/my-afaz-agent, branch main) সিঙ্ক করো। বাংলায় কাজ করো আর বাংলায় রিপোর্ট দাও। GitHub-এর push মেথড আগে থেকে approve করা যায় না — প্রত্যেক রানের push-এ Boss-এর অনুমোদন কার্ড আসবে; কার্ড না পেলে ওই ভাগ বাকি রেখে রিপোর্টে লিখে দাও, পরের রবিবার আবার চেষ্টা করবে।

ধাপ ১ — স্টেজিং নতুন করে বানাও: `~/workspace/system/github-backup-staging/my-afaz-agent/` ফোল্ডারটা নতুন করে তৈরি করো। সোর্স: হোম রুটের AGENTS.md, SOUL.md, IDENTITY.md, USER.md, MEMORY.md, TOOLS.md, PROACTIVE_PREFERENCES.md; আর ডিরেক্টরি custom-skills, system, idea-box, content-giants, daily-mistakes-content, trading, icp, radiant-sourcing, mafar, property-preservation, radiant-events, daughters, people, goals, cron.d (সব `~/workspace/`-এর ভেতর)। শুধু *.md, *.yaml, *.yml, *.json, *.txt ফাইল নাও।

ধাপ ২ — অডিট (বাদ-তালিকা, কখনো ভেঙো না): node_modules সব বাদ; Radiant-এর বায়ার-লিড ডেটা সব বাদ (run*/leads JSON, buyer-list/README.md, REVERIFY-40-HELD-2026-11-30.md, RERUN-QUEUE-2026-11-29.md, MAIL-LOG*, NEXT-BATCH*, BUYER-PIPELINE, CATCH-UP); Somuj মামার ভয়েস-নোট সামারি + SOBUJ-REPORT বাদ; কোনো .env/.pem/.key/.csv/.xlsx ফাইল নেবে না। সিক্রেট-প্যাটার্ন স্ক্যান চালাও (password/token/secret/key) — আসল সিক্রেট পেলে push বন্ধ করে Boss-কে জানাও। স্টেজিং রুটে বাংলায় লেখা README.md রাখো (কী আছে, কী নেই, restore কীভাবে)।

ধাপ ৩ — ডিফ: প্রতিটা স্টেজিং ফাইলের sha1 বের করে `~/workspace/system/github-backup-staging/last-sync-manifest.tsv`-এর সঙ্গে মেলাও। শুধু বদলানো + নতুন ফাইলগুলো push করবে। কিছু না বদলালে কিছু push করবে না — "কোনো বদল নেই" বলে রিপোর্ট দাও।

ধাপ ৪ — হেড যাচাই: push-এর আগে `list_commits` দিয়ে দেখো main ব্রাঞ্চের হেড SHA সিঙ্ক-রেকর্ডের শেষ এন্ট্রির commit_sha-এর সঙ্গে মেলে কি না। না মিললে (অন্য কেউ কিছু লিখেছে) push বন্ধ করে রিপোর্টে জানাও — জোর করে ওভাররাইট করবে না।

ধাপ ৫ — push: বদলানো ফাইলগুলোকে ৪,০০০,০০০ বাইট (raw) করে ভাগ করো, এক ভাগে ২০০০ ফাইলের বেশি নয় (স্ন্যাপশট সীমা ১৬ MiB, ম্যানিফেস্ট ১ MiB NUL-শেষ)। প্রত্যেক ভাগ `/opt/hatch/bin/github push-files --owner mjubair2016 --repo my-afaz-agent --branch main --message "Weekly sync YYYY-MM-DD: part N/M (K files)" --source-dir ~/workspace/system/github-backup-staging/my-afaz-agent --paths-file <chunk.nul>` দিয়ে পাঠাও। সফল push-এর ফাইলগুলো দিয়েই শুধু manifest আপডেট করবে। প্রত্যেক সফল push-এর পর সিঙ্ক-রেকর্ড `~/workspace/system/github-backup-staging/my-afaz-agent.muse-github-snapshot-sync.json`-এ (সোর্স ফোল্ডারের পাশে, ভেতরে নয়) এন্ট্রি যোগ করো: {owner, repo, branch, source_dir, commit_sha, paths} — নিশ্চিত কমিট SHA দিয়েই, অনুমান নয়। মুছে যাওয়া ফাইল রেপো থেকে মোছা যায় না (push_files শুধু যোগ/বদল করে) — মুছে যাওয়া ফাইলের তালিকা রিপোর্টে দেবে, রেপো থেকে মুছবে না।

ধাপ ৬ — যাচাই: `list_commits` দিয়ে কমিটগুলো দেখো আর ২-৩টা ফাইল `get_file_contents` দিয়ে মিলিয়ে দেখো।

ধাপ ৭ — মাসিক restore টেস্ট (মাসের প্রথম রবিবার হলে): রেপো থেকে README.md সহ ১০টা এলোমেলো ফাইল ডাউনলোড করে স্থানীয় sha1-এর সঙ্গে মেলাও; ফল রিপোর্টে দাও।

রিপোর্ট (মেইন চ্যাটে, বাংলায়): কত ফাইল বদলেছে/নতুন, কতটা push হয়েছে (কমিট SHA সহ), কোনো ভাগ অনুমোদনের অপেক্ষায় থাকলে কোনটা, মুছে যাওয়া ফাইল থাকলে তার তালিকা, restore টেস্টের ফল (মাসের প্রথম রবিবার হলে)। সংখ্যা যাচাই করে লিখবে, অনুমান নয়।
