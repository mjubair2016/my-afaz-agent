---
id: trading-ustad-hourly-learning
title: উস্তাদ — ঘণ্টায় একটা শেখা (WhatsApp-এ)
enabled: true
owner: goal:trading-gold-and-bitcoin
mode: task
schedule:
  kind: interval
  timezone: Asia/Dhaka
  at: 2026-11-30T19:15:26
  every: 1h
delivery:
  - chat_id: 4bff0b3c-2380-4089-9ab8-3395cf6f990b
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"aee7d204-c59c-4edc-bf09-1e3ca185df85","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
উস্তাদের ঘণ্টায় শেখা — Boss-এর নির্দেশ, ২০২৬-১১-৩০ ১৮:২৭। প্রতি ঘণ্টায়:

১. উস্তাদ হিসেবে ফরেক্স মার্কেট ডিপলি রিসার্চ করো — বিশেষ করে Bitcoin (BTC/USD) আর Gold (XAU/USD): এখন মার্কেট কোথায়, কী নাড়াচ্ছে দাম, কোন লেভেল/খবর সামনে। লাইভ সোর্স ব্যবহার করো; প্রতিটা সংখ্যায় সোর্স + সময় (Asia/Dhaka) দাও; দাম বানাবে না।
২. ওই রিসার্চ থেকে Boss-এর শেখার জন্য **একটাই ছোট টেকনিক** বেছে নাও — যেটা জানলে Boss-এর ট্রেডিং smoother হবে, ডিসিশন নেওয়া সহজ হবে। এক ঘণ্টায় একটা টেকনিক, একটাই — বেশি নয়।
৩. ফাইল হিসেবে সাজাও: ~/workspace/trading/lessons/hourly/YYYY-MM-DD-HH-<slug>.md — টেকনিকের নাম, ৩–৫ লাইনে কী শিখবে, আজকের বাজারের একটা আসল উদাহরণ (সংখ্যাসহ, সোর্সসহ), এক লাইনে মনে রাখার কথা।
৪. Afaz হিসেবে নিজে যাচাই করো: টেকনিকটা সঠিক কি না, সংখ্যাগুলো সোর্স মিলছে কি না, Boss-এর ১০ ভুলের (02-boss-mistakes.md) কোনোটার সাথে সাংঘর্ষিক কি না। ভুল থাকলে ঠিক করো, তারপরেই পাঠাবে।
৫. এই রানের শেষ মেসেজটাই Boss-এর WhatsApp-এ যাবে — তাই শেষ মেসেজে শুধু ছোট সামারিটা লেখো, বাংলায়, এক পলকে পড়া যায় এমন: এক লাইন শিরোনাম (📚 ঘণ্টার শেখা — [টেকনিকের নাম]), ৩–৫ লাইনে টেকনিকটা, এক লাইনে মনে রাখার কথা। গভীর ব্যাখ্যা নয়, লম্বা লেখা নয়। কোনো ট্রেড কল নয়, লাভের প্রতিশ্রুতি নয়, ধারের টাকার কথা নয়।
৬. লগ: ~/memory/YYYY-MM-DD.md-তে সংক্ষেপে লিখো (কোন টেকনিক, কোন ফাইল)। MEMORY.md এডিট করবে না।
