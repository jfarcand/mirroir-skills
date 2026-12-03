---
version: 1
name: Search Mail by Sender
app: Mail
ios_min: "17.0"
locale: "en_US"
tags: ["mail", "search", "read-only", "remember", "assistant"]
---

Find the mail from a sender and summarize the latest messages. Nothing is
changed.

What the screens do (measured on iOS 26, English): "Search" is at the bottom
of the inbox. Typing shows "Top Results", then suggestions such as "Sender
contains: <text>" and "Subject contains: <text>"; "All Mailboxes" and
"Current Mailbox" choose the scope.

## Steps

1. Launch **Mail**
2. If "All Inboxes" is not visible, press back
3. Wait for "All Inboxes" to appear
4. Tap "Search"
5. Type "${SENDER}"
6. Wait for "Sender contains" to appear
7. Tap "Sender contains: ${SENDER}"
8. Remember: Read the sender, date, subject and preview of the messages found, newest first.
9. Summarize: The latest mail from ${SENDER}, one line per message.
