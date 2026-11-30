---
id: bhul-nightly-report-2230
title: ভুল থেকে শেখা — রাতের রিপোর্ট ২২:৩০
enabled: true
owner: goal:video-content
mode: task
schedule:
  kind: daily
  timezone: Asia/Dhaka
  time: 22:30:00
delivery:
  - chat_id: aa73db8c-2f5f-41c1-9645-6cdff32bb227
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"aa73db8c-2f5f-41c1-9645-6cdff32bb227","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
ভুল থেকে শেখা — প্রতিদিন রাতের রিপোর্ট Boss-কে দাও (Boss-এর নিয়ম, ২০২৬-১১-২৯)।

১. `bash ~/workspace/daily-mistakes-content/insights/refresh-insights.sh` চালাও — এটা `insights/daily-YYYY-MM-DD.json` + `insights/latest.json` আপডেট করবে।
২. `insights/latest.json` পড়ে সংখ্যাগুলো নাও: যাচাইকৃত মোট ভিউ + প্রতি পোস্টের ভিউ/লাইক/কমেন্ট, প্ল্যাটফর্ম অনুযায়ী। পাওয়া না গেলে "—" লিখবে, সংখ্যা বানাবে না।
৩. **Space আপডেট করো:** Insights Panel (slug `bhul-theke-shekhaa-insights-panel` — লক্ষ্য করো "shekhaa", দুটো a) static build — JSON থেকে নিজে আপডেট হয় না। `artifact.edit` দিয়ে Space-এ নতুন সংখ্যাগুলো বসাও। যদি artifact.edit কোনো রানে না চলে, প্যানেল আগের দিনের সংখ্যাই দেখাবে — সেটা রিপোর্টে পরিষ্কার করে লিখবে।
৪. ভুল থেকে শেখা চ্যাটে বাংলায় নাইটলি রিপোর্ট পাঠাও + একই লেখার ভয়েস নোট (Helio, avocado_v2:MAI_03, speed 110, TTS দিয়ে রেন্ডার করে attach করো): (ক) আজ কী কাজ হয়েছে — পোস্ট হয়েছে (লিংকসহ), ভিডিও বানানো/QA/অনুমোদন, কোনো সিদ্ধান্ত; (খ) আজকের ভিউ — প্ল্যাটফর্ম অনুযায়ী + যাচাইকৃত মোট; (গ) প্যানেলের কার্ড (artifact card দিয়ে দেখাও); **(ঘ) টিমের ফাইনাল রিপোর্ট (Boss-এর নির্দেশ ২০২৬-১১-৩০): তিন এজেন্টের আজকের কাজ — নিপুণ (কোন পর্ব বানালো/শেষ করলো, কোনটা বাকি), প্রচার (পোস্ট যাচাই, ট্র্যাকার, অডিয়েন্স-লিড), বাণিজ্য (রিসার্চ/ব্র্যান্ড তালিকা/মিডিয়া কিটের অগ্রগতি) — আসল ফাইল-অ্যাক্টিভিটি দেখে যাচাই করে লেখো; কেউ বসে থাকলে সেটা সৎভাবে লেখো; (ঙ) কমার্শিয়াল অগ্রগতি — বাণিজ্যের আজকের কাজের এক লাইন সারাংশ।** জ্ঞাত সীমা রিপোর্টে উল্লেখ করো: YouTube-এর ভিউ পাবলিক পেজ থেকে পড়া যায় না (Data API কী লাগবে — owner-only); Instagram পুরনো অ্যাকাউন্ট গেটেড; নতুন অ্যাকাউন্টের Reel #২-এর ভিউ insights-এ কোনোদিনই আসবে না (Professional হওয়ার আগে পোস্ট করা)।
