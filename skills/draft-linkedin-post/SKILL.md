---
name: draft-linkedin-post
description: Draft a LinkedIn post or article in LeadHub. Use when the user asks to write, draft, or prepare a LinkedIn post, LinkedIn article, or social content for their LeadHub workspace.
---

To draft LinkedIn content in LeadHub:

1. If the topic is missing, ask for it. Ask whether it should be a short post or an article, and default to a post.
2. If the user attaches an image, GIF, PDF, or video, call `get_media_rules` first, then call `upload_media` with a public HTTPS `url`. Use the returned `url` in the post's `media`. Never use local file paths or invented base64.
3. For a post, call `create_post` with `status` set to `draft`, unless the user explicitly asks for it to be ready. For an article, call `get_article_rules` first, then `create_article` with `status` set to `draft`.
4. Reply with the title, a short preview of the body, and the item's id. Do not schedule or publish in this step. Offer to schedule it next.

