---
id: branding-comments-check
title: Morning comment replies — Facebook, Instagram, Threads, LinkedIn
enabled: true
mode: task
schedule:
  kind: daily
  timezone: Asia/Dhaka
  time: 10:00:00
delivery:
  - chat_id: 4243b209-edef-4bdc-b87e-4d701123793c
metadata:
  tags: [cron:exact-time]
  predicted_connector_permissions:
  - connector: facebook_cli
    method: post.comments.read
  - connector: instagram
    method: fetch-post-comments
  - connector: solmarrow
    method: list_posts
  - connector: threads
    method: publish-post
  originating_chat_context_json: '{"chat_id":"4243b209-edef-4bdc-b87e-4d701123793c","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"1cc529db-45ed-4880-8863-36f3f72433a9"}'
  presentation_locale: en-US
---
Morning comment check for Boss's social media (Boss's rule, 2026-11-29). Every day at 10:00 Asia/Dhaka, in the Social Media Marketing chat (chat_id 4243b209-edef-4bdc-b87e-4d701123793c):

1. Read ~/workspace/social-media-marketing/BRANDING-PLAN.md (comment-replies section) and the drafts in ~/workspace/social-media-marketing/drafts/ to know which posts are live.
2. Check NEW comments/replies since yesterday on Boss's recent posts: Facebook (facebook-cli post comments read on his recent posts), Instagram (instagram-cli fetch-post-comments on his recent posts), Threads (threads-cli — read replies on his recent posts). For LinkedIn, check via SolMarrow list_posts / get_analytics for comment counts and read what is available; SolMarrow cannot reply to comments, so draft replies for Boss to paste.
3. Reply to the comments worth answering — warmly, in Boss's voice (as Jubayer, never as Afaz), inspiringly, so commenters feel encouraged. Each reply shows Boss an approval card first. Never invent claims, numbers, buyer names or promises. Ignore spam; do not hide anything unless Boss says so.
4. Report in Bengali, with a voice note: which posts got comments, what was replied (with the reply text), and any comment that needs Boss himself (e.g. a buyer inquiry or a sensitive question) — flag those instead of replying.
5. Never publish a post in this run; this run only handles comments.
