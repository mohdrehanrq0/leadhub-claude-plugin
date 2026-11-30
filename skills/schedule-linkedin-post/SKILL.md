---
name: schedule-linkedin-post
description: Schedule, reschedule, or cancel a LinkedIn post or article in LeadHub. Use when the user asks to schedule, queue, publish later, reschedule, or cancel a LinkedIn post or article.
---

To schedule a LinkedIn post or article in LeadHub:

1. Find the item. Use `list_posts` or `list_articles` with `status` set to `draft` or `ready`, or `get_post` or `get_article` if the user gives an id.
2. Confirm the date, time, and timezone when the user didn't give them. Pass `scheduleWhen` as an ISO 8601 datetime with a timezone offset. Use `now` only after the user confirms they want it published immediately.
3. Schedule with `update_post` (add `scheduleWhen`) for posts, or `schedule_article` for articles.
4. To cancel or reschedule, use `update_post` or `update_article` with `cancelSchedule` set to true, or with a new `scheduleWhen`.
5. Reply with the item's title, its scheduled time in the user's timezone, and its status.

