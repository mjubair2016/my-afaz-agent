# Insights Panel — রাতের cron সেটআপ (Afaz বানাবে)

Boss-এর নিয়ম (২০২৬-১১-২৯ ~২০:০১): প্রতিদিন রাত **২২:৩০**-এ Afaz Boss-কে নাইটলি রিপোর্ট দেবে —
আজ কী কাজ হয়েছে + Insights Panel-এর সংখ্যা (আজকের পোস্টগুলোর ভিউ, প্ল্যাটফর্ম অনুযায়ী + সার্বিক মোট)।

## Cron তৈরি করো (Afaz)

- **ধরন:** goal-owned cron, goal `video-content`, ভুল থেকে শেখা চ্যাটে।
- **সময়:** প্রতিদিন **২২:৩০ Asia/Dhaka**।
- **কাজ (cron বডিতে):**
  1. `bash ~/workspace/daily-mistakes-content/insights/refresh-insights.sh` চালাও — এটা
     `insights/daily-YYYY-MM-DD.json` + `insights/latest.json` আপডেট করবে।
  2. `insights/latest.json` পড়ে সংখ্যাগুলো নাও (যাচাইকৃত মোট + প্রতি পোস্টের ভিউ/লাইক/কমেন্ট,
     পাওয়া না গেলে "—")।
  3. **Space আপডেট করো:** Space-টি static build — JSON থেকে নিজে আপডেট হয় না। তাই cron
     রানার `artifact.edit` দিয়ে Space-এ নতুন সংখ্যাগুলো বসাবে (slug: নিচে দেখো)।
     যদি artifact.edit কোনো রানে না চলে, প্যানেল আগের দিনের সংখ্যাই দেখাবে — সেটা রিপোর্টে
     পরিষ্কার করে লিখবে, সংখ্যা বানাবে না।
  4. নাইটলি রিপোর্টে Boss-কে দাও: আজকের কাজের সংক্ষেপ + প্যানেলের লিংক + যাচাইকৃত মোট ভিউ।

## Space

- **নাম:** ভুল থেকে শেখা — Insights Panel
- **Slug:** `bhul-theke-shekhaa-insights-panel` (লক্ষ্য করো: "shekhaa" — দুটো a)
- **স্ট্যাটাস:** তৈরি ও যাচাইকৃত (২০২৬-১১-২৯ রাত ৮:১১) — ডেস্কটপ + মোবাইল (390px) স্ক্রিনশটে সব সংখ্যা latest.json-এর সঙ্গে হুবহু মিলেছে; কোনো console error নেই।
- **লিংক:** পাবলিক লিংক শেয়ার করা হয়নি — Afaz artifact কার্ড দিয়ে Boss-কে দেখাবে (নাইটলি রিপোর্টে)।

## সীমা (জেনে রাখো)

- **YouTube:** ভিউ/সাবস্ক্রাইবার পাবলিক পেজ থেকে পড়া যায় না — সবসময় "—"। স্বয়ংক্রিয়ভাবে
  পড়তে YouTube Data API v3 কী লাগবে — সেটা owner-only সিদ্ধান্ত; কী পেলে
  `refresh-insights.sh`-এ YouTube অংশ যোগ করা যাবে।
- **Instagram পুরনো অ্যাকাউন্ট (@bhulthekeshikha):** গেটেড (সেলফি যাচাই বাকি) — CLI-তে পড়া
  যায় না, সবসময় "—"। গেট খুললে আবার পড়া যাবে।
- **Instagram নতুন অ্যাকাউন্ট (@bhulthekeshikha.bd):** Professional হওয়ার আগে পোস্ট করা
  Reel #২-এর ভিউ insights-এ কোনোদিনই আসবে না (`media_posted_before_professional_conversion`)।
  Professional হওয়ার পরের পোস্টগুলোর ভিউ আসবে।
- **TikTok:** ভিডিও না থাকলে ভিউ ০। ভিডিও পোস্ট হলে স্ক্রিপ্টে TikTok পড়ার উপায় যোগ করতে হবে
  (এখন কোনো TikTok CLI নেই — Afaz সিদ্ধান্ত নেবে)।
- **Facebook:** পোস্ট তালিকায় শুধু "Video published" আইটেম নেওয়া হয় — প্রোফাইল ছবি/লোগো
  আপডেটের পোস্ট বাদ যায়। ফেচ ব্যর্থ হলে আগের মান রাখা হয়, status "stale" হয়।

## ফাইল

- `insights/latest.json` — সর্বশেষ সংখ্যা (Space-এর উৎস)
- `insights/daily-YYYY-MM-DD.json` — দিনভিত্তিক আর্কাইভ
- `insights/refresh-insights.sh` — রিফ্রেশ স্ক্রিপ্ট (পরীক্ষিত ২০২৬-১১-২৯ রাত ৮:০৯)
