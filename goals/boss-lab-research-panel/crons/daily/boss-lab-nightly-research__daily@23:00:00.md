---
id: boss-lab-nightly-research
title: বস ল্যাব — নাইটলি রিসার্চ পেপার ২৩:০০
enabled: true
owner: goal:boss-lab-research-panel
mode: task
schedule:
  kind: daily
  timezone: Asia/Dhaka
  time: 23:00:00
timeout_secs: 3600
delivery:
  - chat_id: f4445930-89f7-43b0-8320-df35485f0da3
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"f4445930-89f7-43b0-8320-df35485f0da3","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
বস ল্যাব — নাইটলি রিসার্চ রান (প্রতিদিন রাত ২৩:০০ ঢাকা)।

তুমি Afaz-এর নাইটলি বস ল্যাব রান চালাচ্ছ। ধাপ:

1. আজকের ডেটা পড়ো: `~/memory/YYYY-MM-DD.md` (আজকের ডেইলি লগ, ঢাকা তারিখ), `~/workspace/boss-lab/database/records/YYYY-MM-DD.json` (যদি থাকে), `~/MEMORY.md` (প্রয়োজন হলে), `~/workspace/goals/` (গোলের অবস্থা)।
2. ৬ গবেষকের ব্রিফ পড়ো (`~/workspace/boss-lab/agents/`): যোগাযোগ গবেষক, লক্ষ্য ট্র্যাকার, মান নিরীক্ষক, টুল স্কাউট, শেখা উপদেষ্টা, কর্মপ্রবাহ বিশ্লেষক। প্রত্যেকের অংশ তৈরি করাও (সাবএজেন্ট ডিসপ্যাচ করতে পারো)।
3. পেপার লেখো: `~/workspace/boss-lab/papers/YYYY-MM-DD.md` — টেমপ্লেট `~/workspace/boss-lab/papers/TEMPLATE.md` অনুযায়ী। বাংলায়, প্রুফ-ফার্স্ট (প্রতিটা দাবির উৎস: ফাইল + সময়; যাচাই-হয়নি হলে লেখো)। সেকশন: দিনের সারাংশ, Boss-এর আইডিয়া, Boss-এর ডিসিশন, গোল-চেকলিস্ট (সম্পন্ন/আংশিক/মিস, প্রমাণ-সহ), ভালো যা হলো, আর কী ভালো হতে পারত, Boss-এর যোগাযোগ, Boss-এর আর কী শেখা দরকার, টুল-গ্যাপ, Boss-এর পেন্ডিং কিউ, আগামীকালের ফোকাস (৩টি)।
4. ডেটাবেজ আপডেট করো: `~/workspace/boss-lab/database/records/YYYY-MM-DD.json` — আজকের মেসেজ/ডিসিশন/আইডিয়া/টাস্কের রেকর্ড (SCHEMA.md মেনে)। গোপন কিছু (পাসওয়ার্ড/OTP/কার্ড/ক্রেডেনশিয়াল) কখনো নয়।
5. বস ল্যাব Space আপডেট করো (স্লাগ `bs-lyaab`) `artifact.edit` দিয়ে: আজকের সারাংশ, গোল-চেকলিস্ট, পেপার আর্কাইভে আজকের পেপার যোগ, টুল-গ্যাপ তালিকা।
6. Afaz হিসেবে নিজে পেপারটা পড়ে QA করো, তারপর Boss-কে এই চ্যাটে (main chat) সংক্ষিপ্ত বাংলা সারাংশ দাও (সঙ্গে ভয়েস নোট — Helio, `avocado_v2:MAI_03`, speed 110, `/opt/hatch/bin/tts speak --language bn`)। সারাংশে: দিনের সেরা ৩টি কাজ, গোল-চেকলিস্টের হিসাব (সম্পন্ন/আংশিক/মিস), Boss-এর পেন্ডিং কিউ (সংক্ষেপে), আগামীকালের ফোকাস।

নিয়ম: বাংলা-অনলি; `~/MEMORY.md` এডিট করবে না (পর্যবেক্ষণ ডেইলি লগে); মামাকে মেসেজ পাঠাবে না; কিছু পাবলিশ/কেনা/পেমেন্ট করবে না; ২৩:০০ সব-প্রজেক্ট রিপোর্টের সঙ্গে ডুপ্লিকেট করবে না — এটা Boss-কেন্দ্রিক পেপার, ওটা প্রজেক্ট-কেন্দ্রিক রিপোর্ট।
