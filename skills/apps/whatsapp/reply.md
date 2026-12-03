---
version: 1
name: Reply on WhatsApp
app: WhatsApp
ios_min: "17.0"
locale: "en_US"
tags: ["whatsapp", "messaging", "reply", "assistant"]
---

Write a reply in a WhatsApp chat. The message is sent only after the user
reads it and says yes.

What the screens do (measured in WhatsApp for iOS 26, English):
- From "Chats", tapping a name opens the chat. The chat is found by
  scrolling the list, not with the search field: on its results screen the
  OCR tap points came out wrong, so a tap there can miss.
- The message field is the long
  pill at the bottom, between "+" and the camera.
- Once text is typed, a green send arrow with no label replaces the
  microphone at the bottom right.
- To abandon a draft, select it all (Cmd+A) and press Delete. Do not press
  Return: it can send.

## Steps

1. Launch **WhatsApp**
2. If "Chats" is not visible at the top, press back
3. Scroll until "${CONTACT}" is visible
4. Tap "${CONTACT}"
5. Remember: Read the last few messages of the chat so the reply fits the conversation.
6. Tap the message field at the bottom of the screen
7. Type "${MESSAGE}"
8. Remember: Show the user the chat name and the typed message, and ask whether to send it. If they say no, select the text with Cmd+A, press Delete, and stop.
9. Tap the green send arrow at the bottom right
10. Verify "${MESSAGE}" is visible in the chat
