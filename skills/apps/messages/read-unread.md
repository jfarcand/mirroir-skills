---
version: 1
name: Read Unread Messages
app: Messages
ios_min: "17.0"
locale: "en_US"
tags: ["messages", "read-only", "remember", "summarize", "assistant"]
---

Summarize the conversations with unread messages. Nothing is sent; opening a
conversation marks it read.

What the screens do (measured on iOS 26, English): Messages reopens what was
open last (a conversation: press back; an unfinished "New Message" sheet: the
X at its top right). The list shows "Edit", "Messages" and "Search"; each row
has the contact, the time and the last message, with a blue dot when unread.

## Steps

1. Launch **Messages**
2. If "Search" is not visible, leave the open screen: close a "New Message" sheet with the X at its top right, or press back from a conversation
3. Wait for "Edit" to appear
4. Remember: For each row with an unread dot, read the contact, the time and the last message. Scroll if more unread rows follow.
5. Summarize: The unread conversations, one line each, and anything that needs an answer.
