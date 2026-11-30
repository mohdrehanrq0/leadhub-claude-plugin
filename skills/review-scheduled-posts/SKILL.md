---
name: review-scheduled-posts
description: Review the state of LinkedIn posts and articles in LeadHub, such as what is scheduled, waiting, published, or failed. Use when the user asks what is scheduled, what needs attention, what went out, or what is still in draft.
---

To review LinkedIn content in LeadHub:

1. Call `list_posts` for posts and `list_articles` for articles. Filter by the status the user asked about: `scheduled`, `needs_attention` (failed), `published`, `draft`, or `all`.
2. Summarize the results in a table with the columns: title, status, scheduled or published time, and link when one exists.
3. Call out anything with `needs_attention` and include its last error message.
4. These tools only read data. Do not change any post or article during a review. Offer to make changes only if the user asks.

