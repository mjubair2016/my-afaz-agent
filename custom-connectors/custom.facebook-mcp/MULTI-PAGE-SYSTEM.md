# Facebook MCP — মাল্টিপল পেজ সিস্টেম

> **Boss-এর নির্দেশ (2026-12-01 ~01:23):** একাধিক পেজ এই সিস্টেমের সাথে কনফিগার করতে হবে — সিস্টেমটা ওইভাবেই বানানো।
> **সর্বশেষ যাচাই:** 2026-12-01 ~01:23 (get_page_info + get_page_posts লাইভ)।

## ডিজাইন (এক পেজ = এক টোকেন = এক প্রোভাইডার)

- প্রতিটা পেজের আলাদা **Page access token** থাকে, আলাদা **provider** (`custom.facebook-mcp-<slug>`) হিসেবে Secure Vault-এ জমা থাকে।
- রেজিস্ট্রি: `pages.yaml` — সব পেজ, page_id, provider, স্ট্যাটাস এক জায়গায়।
- রানার: `bin/fb-run.py [--provider <provider>] <PAGE_ID> call-tool --name <tool> --arguments-file <json>`
- একই পোস্ট N পেজে দিতে হলে N বার চালাতে হয় (প্রতি পেজে একবার) — সার্ভার এক রানে এক PAGE_ID নেয়।

## স্ট্যাটাস (যাচাই করা)

> **Boss 2026-12-01 01:39:** "এটা আমরা মালিক না — ভুল থেকে শেখারটা রাখো, মাফারেরটা কালকে দিচ্ছি।" অর্থাৎ এখন শুধু ভুল থেকে শেখা কনফিগার থাকবে; মাফারের টোকেন কালকে (১ ডিসে) আসবে; বাকি ৭টা পেজে হাত দেওয়া যাবে না।

| পেজ | Graph page_id | Provider | টোকেন | অবস্থা |
|---|---|---|---|---|
| ভুল থেকে শেখা | 1561796923683442 | custom.facebook-mcp | ✅ আছে | পড়া যাচাই হয়েছে (info + posts); পোস্ট করা এখনো পরীক্ষা হয়নি |
| Mafars | 1401329669739475 | custom.facebook-mcp-mafars | ⚠️ আছে, কিন্তু পোস্ট করা যায় না | পড়া যায় (info + posts ✅); পোস্টে OAuth 200 — `pages_manage_posts` + `pages_read_engagement` পারমিশন নেই |
| Safi Trading | 105890772127495 | custom.facebook-mcp-safi-trading | ❌ নেই | ক্যাপচার লিংক বানানো আছে (23:1x) — টোকেন দিলেই যোগ হবে |
| Safi Trading Int. | 100753635040257 | custom.facebook-mcp-safi-trading-int | ❌ নেই | একই |
| Safi Jubair Vlog | 108878641368310 | custom.facebook-mcp-safi-jubair-vlog | ❌ নেই | একই |
| Safi Apparels | 103902244777043 | custom.facebook-mcp-safi-apparels | ❌ নেই | একই |
| Safi Fashion | 105847761244594 | custom.facebook-mcp-safi-fashion | ❌ নেই | একই |
| Safi Export Zone | 434415180652539 | custom.facebook-mcp-safi-export-zone | ❌ নেই | একই |
| Bazaar Ghaat | 805411869833085 | custom.facebook-mcp-bazaar-ghaat | ❌ নেই | একই |

## নতুন পেজ যোগ করার নিয়ম (Boss-এর ধাপ)

1. Graph API Explorer খুলে নিজের Facebook অ্যাপ বাছুন।
2. **Generate Access Token**-এ পারমিশন টিক দিন: `pages_manage_posts`, `pages_read_engagement`, `pages_read_user_content`, `pages_messaging`, `pages_show_list`, `read_insights`।
3. **Generate বোতামের টোকেনটা বসাবেন না** — ওটা ইউজার টোকেন, পোস্ট করা যায় না।
4. Explorer-এর query বক্সে `me/accounts` লিখে Submit করুন; ফলে আসা তালিকায় ওই পেজের পাশে যে `access_token` দেখাবে, সেটাই পেজের টোকেন — সেটা কপি করুন।
5. ওই পেজের ক্যাপচার লিংকে (provider `facebook-mcp-<slug>`) টোকেনটা বসান।

## নতুন পেজ যোগ করার নিয়ম (Afaz-এর ধাপ)

1. `pages.yaml`-এ পেজটা যোগ করুন (নাম, Graph page_id, provider, স্ট্যাটাস)।
2. যাচাই করুন: `get_page_info` + `get_page_posts` — দুটোই ঠিক থাকলে টোকেন ঠিক আছে।
3. পোস্টের আগে একবার ছোট পরীক্ষা — প্রথম পোস্ট Boss-এর অনুমোদন নিয়ে।

## গুরুত্বপূর্ণ শিক্ষা (2026-12-01 ~00:32 — ভুল থেকে শেখা)

- **profile.php?id= নম্বরটা পেজের আইডি নয় — ওটা প্রোফাইল আইডি।** ব্রাউজারের URL থেকে নেওয়া 61597015743848 দিয়ে Graph API বলে "object does not exist" (100/33)। আসল Graph page_id পাওয়া যায় `facebook-cli pages list` থেকে বা Explorer-এর `me/accounts` থেকে।
- উদাহরণ: Mafars — page_id `1401329669739475`, profile_id `61597015743848`; ভুল থেকে শেখা — page_id `1561796923683442`, profile_id `61596689475929`।
- **টোকেনের মেয়াদ:** Explorer টোকেন ~১–২ ঘণ্টা চলে; মেয়াদ শেষ হলে একই প্রোভাইডারের reconnect লিংকে আবার বসাতে হয়। ৬০ দিনের long-lived টোকেন লাগলে অ্যাপ ড্যাশবোর্ড থেকে নিতে হয় — Boss-কে জানাতে হবে।

## পোস্ট করার নিয়ম

- লেখা পোস্ট: `post_to_facebook` — আর্গুমেন্ট `{"message": "..."}`।
- ছবিসহ পোস্ট: `post_image_to_facebook` — `{"image_url": "...", "caption": "..."}`।
- শিডিউল: `schedule_post`।
- **লেখা (write) টুল চালানোর আগে প্রতিবার Boss-এর অনুমোদন লাগবে — নীরবে চালানো যাবে না।**
- পোস্টের পর `get_page_posts` দিয়ে যাচাই করে Boss-কে লিংক দিতে হবে।
