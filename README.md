# my Afaz Agent — Total System Backup

আফাজের পুরো সিস্টেমের **প্রাইভেট ব্যাকআপ**। মালিক: Jahidul Hasan Jubayer (GitHub: mjubair2016)।

## এটা কী

- আফাজের total system — স্কিল, সিস্টেম ডক, আইডিয়া বক্স, সব প্রজেক্টের প্ল্যান/গবেষণা/ব্রিফ, গোল, মেমরি।
- কোনো প্রজেক্টের কোড নয় — **পুরো সিস্টেমটাই**।
- উদ্দেশ্য: যেকোনো সময় restore করা যাবে — আফাজ হোক বা অন্য কোনো এজেন্ট হোক।

## কী আছে

- `AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md` — আফাজের নিয়ম, পরিচয়, মালিকের তথ্য, মেমরি
- `custom-skills/` — সব কাস্টম স্কিল (SKILL.md + ডক)
- `system/` — Powerhouse, Production House, router, QA, doctrine, GitHub backup প্ল্যান
- `idea-box/` — সব বিজনেস আইডিয়া
- `content-giants/`, `daily-mistakes-content/`, `trading/`, `icp/`, `radiant-sourcing/`, `mafar/`, `property-preservation/`, `radiant-events/`, `daughters/`, `people/`, `goals/`, `cron.d/` — প্রজেক্টের টেক্সট সিস্টেম

## কী নেই (ইচ্ছা করে বাদ)

- **কোনো secret নেই** — .env, API key, টোকেন, পাসওয়ার্ড, SSH key কিছু নেই
- **বায়ার ইমেইল লিস্ট নেই** — Radiant-এর বায়ার ডেটা এখানে নেই
- **মিডিয়া নেই** — ভিডিও, ছবি, ভয়েস নোট নেই
- **বাইনারি/টুলস নেই** — reinstall করা যায় বলে বাদ
- **প্রাইভেট পারিবারিক জিনিস নেই** — মেয়েদের ছবি, সোমুজ মামার প্রাইভেট নোট নেই

## Restore কীভাবে

1. এই repo clone করা।
2. ফাইলগুলো নিজের workspace-এ জায়গামতো বসানো।
3. Secret/credential আলাদাভাবে Secure Vault / connector থেকে বসানো (এই repo-তে সেগুলো নেই — ইচ্ছা করেই)।
4. চলমান cron/agent-এর live state নিজে থেকে ফিরবে না — সেটা আলাদা সেটআপ লাগবে।

## আপডেট

- সাপ্তাহিক sync — নতুন কাজ যোগ হলে এই repo-তেও আসবে।
- **Private — কখনো public নয়।**
