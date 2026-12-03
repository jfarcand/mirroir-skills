---
version: 1
name: Catch Up on WhatsApp
app: WhatsApp
ios_min: "17.0"
locale: "en_US"
tags: ["whatsapp", "messaging", "read-only", "remember", "summarize", "assistant"]
---

Summarize the recent WhatsApp chats from the chat list, without opening any
of them, so nothing is marked read and nothing is sent.

What the screens do (measured in WhatsApp for iOS 26, English):
- WhatsApp can reopen the last chat. Its back button has no "<" text: press
  back (the top-left corner) to reach "Chats".
- The list shows "Chats", the search field "Ask Meta AI or Search" (OCR
  often reads "AI" as "Al": match on "Search"), then one
  row per chat: the name, the time ("7:21 PM", "Yesterday", "Monday",
  "2026-11-24") and a two-line preview of the last message.

## Steps

1. Launch **WhatsApp**
2. If "Chats" is not visible at the top, press back
3. Wait for "Search" to appear
4. Remember: For each row dated today or yesterday (a time, or "Yesterday"), read the name, the time, the preview, and an unread count if the row shows one. Scroll while rows are that recent.
5. Summarize: The recent chats, one line each (who, when, what), unread ones first, and anything that looks like it needs an answer.
