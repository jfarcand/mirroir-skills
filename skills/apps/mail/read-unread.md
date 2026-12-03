---
version: 1
name: Read Unread Mail
app: Mail
ios_min: "17.0"
locale: "en_US"
tags: ["mail", "read-only", "remember", "summarize", "assistant"]
---

Summarize the unread mail in the inbox: sender, subject and the gist of each
message. Nothing is changed, but opening a message marks it read.

What the screens do (measured on iOS 26, English): Mail reopens the last
message it showed; the back button at the top left returns to "All Inboxes".
In the list, an unread message has a blue dot at the left edge, then the
sender, time, subject and the first lines of the body.

## Steps

1. Launch **Mail**
2. If "All Inboxes" is not visible, press back
3. Wait for "All Inboxes" to appear
4. Remember: For each message with an unread dot, read the sender, the time, the subject and the preview lines. Scroll down until the messages are older than ${SINCE:-today}.
5. Remember: Open a message only when the preview is too short to summarize it, and tell the user that opening it marked it read.
6. Summarize: The unread mail, one line per message, most urgent first.
