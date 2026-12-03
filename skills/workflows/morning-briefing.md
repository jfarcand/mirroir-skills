---
version: 1
name: Morning Briefing
app: Weather, Calendar, Mail, Messages
ios_min: "17.0"
locale: "en_US"
tags: ["workflow", "cross-app", "weather", "calendar", "mail", "messages", "assistant"]
---

Read the weather, today's schedule and the unread mail, and write a short
briefing as a message to ${RECIPIENT}. The briefing is sent only after the
user reads it and says yes.

It chains three read-only skills: weather/check-forecast,
calendar/check-today and mail/read-unread. Their notes on what each screen
does apply here.

> Note: --- Read: weather, calendar, mail ---
> Note: --- Messages: write the briefing, stop before sending ---

## Steps

1. Launch **Weather**
2. Wait for "H:" to appear
3. Remember: Read the current temperature and conditions, and today's high and low.
4. Press Home
5. Launch **Calendar**
6. Wait for "Today" to appear
7. Tap "Today"
8. Remember: Read today's events listed below the month grid, with their times.
9. Press Home
10. Launch **Mail**
11. If "All Inboxes" is not visible, press back
12. Remember: Read the sender and subject of each unread message (blue dot) from today.
13. Press Home
14. Launch **Messages**
15. If "Search" is not visible, leave the open screen: close a "New Message" sheet with the X at its top right, or press back from a conversation
16. Tap the compose icon at the bottom right, beside "Search"
17. Wait for "New Message" to appear
18. Type "${RECIPIENT}"
19. Remember: Tap the suggestion for ${RECIPIENT} below the "To:" field.
20. Tap the message field at the bottom of the screen
21. Type "Morning: {weather}. Today: {events}. Unread mail: {mail}"
22. Screenshot: "briefing_ready"
23. Remember: Show the user the briefing. Press Return only after they say yes; it sends at once.
