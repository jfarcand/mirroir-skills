---
version: 1
name: Reply to Email
app: Mail
ios_min: "17.0"
locale: "en_US"
tags: ["mail", "reply", "assistant"]
---

Write a reply to an email from a given sender. The reply is sent only after
the user reads it and says yes.

What the screens do (measured on iOS 26, English):
- The message toolbar at the bottom has no text: Archive, Move, Reply (curved
  arrow, the third icon) and Compose at the bottom right.
- The Reply arrow opens a menu: Reply, Reply All, Forward, Archive, Remind Me,
  Flag, Mark as Read, Move Message.
- In the reply, the cursor is in the body above the quoted message. Send is
  the arrow at the top right; the X at the top left offers "Delete Draft".

## Steps

1. Launch **Mail**
2. If "All Inboxes" is not visible, press back
3. Wait for "All Inboxes" to appear
4. Tap "${SENDER}"
5. Remember: Read the message so the reply answers it.
6. Tap the Reply arrow, the third icon of the bottom toolbar
7. Tap "Reply"
8. Wait for "Re:" to appear
9. Type "${REPLY}"
10. Screenshot: "reply_ready"
11. Remember: Show the user the reply. Tap the send arrow at the top right only after they say yes; otherwise tap the X at the top left and then "Delete Draft".
