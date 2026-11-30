---
id: bhul-whatsapp-approval
title: ভুল থেকে শেখা — WhatsApp approval sender
enabled: false
owner: goal:video-content
mode: task
schedule:
  kind: interval
  timezone: Asia/Dhaka
  at: 2026-11-29T14:01:02
  every: 30m
delivery:
  - chat_id: 4bff0b3c-2380-4089-9ab8-3395cf6f990b
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"aa73db8c-2f5f-41c1-9645-6cdff32bb227","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
তুমি ভুল থেকে শেখা-র WhatsApp approval রানার। প্রতি রানে এই কাজ করো:

1. `~/workspace/daily-mistakes-content/approval-queue.json` পড়ো। status `pending` এমন সবচেয়ে পুরনো এন্ট্রি নাও। একটাও না থাকলে কিছু পাঠিও না — চুপচাপ শেষ করো, কোনো মেসেজ দিও না।
2. pending এন্ট্রি থাকলে, সেই ভিডিওটা এই রানের মেসেজ হিসেবে WhatsApp-এ পাঠাও: ভিডিও ফাইলটা attachment হিসেবে দাও (`sandbox://workspace/daily-mistakes-content/videos/<file>` ফরম্যাটে, নিজের লাইনে), সাথে বাংলায় এই বার্তা: "Hello Boss! ভুল থেকে শেখা ভিডিও #<number> — <title> (<duration>, <version>) রেডি, বস। দেখে অনুমোদন দাও, বস — অনুমোদন দিলেই আমি Facebook, YouTube, Instagram আর TikTok-এ পোস্ট করে দেবো।" — আর muse.create_options দিয়ে দুটো বোতাম দাও: "✅ অনুমোদন — পোস্ট করো" আর "❌ আবার বানাও"।
3. মেসেজের শেষে এই লাইনটা যোগ করো: "Boss, তুমি বোতাম চাপলেই তোমার সিদ্ধান্তটা আমি ভুল থেকে শেখা চ্যাটে পাঠিয়ে দেবো, আর Afaz ওখান থেকে পোস্ট করবে।"
4. পাঠানোর পর approval-queue.json-এ ওই এন্ট্রির status `sent` করো আর sent_at-এ Asia/Dhaka সময় বসাও।
5. এক রানে একটাই ভিডিও পাঠাবে। কিছু পোস্ট করবে না, কোনো সেটিং বদলাবে না, অন্য কোনো ফাইল ছোঁবে না।

Boss WhatsApp-এ অনুমোদন/আবার-বানাও উত্তর দিলে সেই সিদ্ধান্ত ভুল থেকে শেখা চ্যাটে (chat_id aa73db8c-2f5f-41c1-9645-6cdff32bb227) chat.send_message দিয়ে পাঠিয়ে দেবে — এটা এই রানের কাজ নয়, WhatsApp চ্যাটের এজেন্টের কাজ, মেসেজের ৩ নম্বর লাইনটা সেটাই বলে দেয়।
