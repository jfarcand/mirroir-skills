---
version: 1
name: Reply to a Conversation
app: Messages
ios_min: "17.0"
locale: "en_US"
tags: ["messages", "reply", "assistant"]
---

Write a reply in an existing conversation. The message is sent only after the
user reads it and says yes.

What the screens do (measured on iOS 26, English): see read-unread for leaving
an open screen. In a conversation, the message field at the bottom reads
"iMessage" (OCR can read it as "¡Message"); tap the field itself, since text
matching "iMessage" can also hit a title at the top.

## Steps

1. Launch **Messages**
2. If "Search" is not visible, leave the open screen: close a "New Message" sheet with the X at its top right, or press back from a conversation
3. Wait for "Edit" to appear
4. Tap "${CONTACT}"
5. Remember: Read the last messages so the reply fits the conversation.
6. Tap the message field at the bottom of the screen
7. Type "${REPLY}"
8. Screenshot: "reply_ready"
9. Remember: Show the user the message. Press Return only after they say yes; it sends at once.
