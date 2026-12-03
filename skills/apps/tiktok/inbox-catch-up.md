---
version: 1
name: TikTok Inbox Catch-Up
app: TikTok
ios_min: "17.0"
locale: "en_US"
tags: ["tiktok", "social", "read-only", "remember", "summarize", "assistant"]
---

Summarize the TikTok inbox: new followers, activity on the user's videos and
messages. Nothing is liked, followed or sent.

What the screens do (measured in TikTok for iOS 26, English):
- Tabs at the bottom: Home, Friends, +, Inbox, Profile. TikTok can reopen
  the screen it showed last, without the tabs: press back to reach them.
- Inbox lists "Activity & new followers" (with a count), "System
  notifications", the message threads and "Suggested accounts".
- "Activity & new followers" opens a screen with the chips "Activity" and
  "New followers" and the sections "Priority" and "Others"; each item ends
  with a date ("Dec 15, 2025", "Oct 11").
- On the Inbox screen, the title "Inbox" at the top opens "Choose who can
  see when you're active", a privacy setting: never tap it. If that sheet
  opens, close it with the X at its top right without choosing.
- Labels can switch between the app's languages while a screen loads: read
  the screen again if it looks half translated.
- The video feeds (For You, Following) are not used: a swipe does not page
  them reliably.

## Steps

1. Launch **TikTok**
2. If "Activity & new followers" is visible, skip to step 5. Otherwise, if "Profile" is not visible at the bottom, press back
3. Tap the Inbox tab, the fourth icon at the bottom (on the Inbox screen the word "Inbox" also titles the page: never tap that title)
4. Wait for "Activity & new followers" to appear
5. Remember: Read the message threads listed in the inbox (who, the last message, its date) and the line under "Activity & new followers" (who started following).
6. Tap "Activity & new followers"
7. Wait for "Priority" to appear
8. Remember: Read the items of the last ${DAYS:-7} days in "Priority" and "Others": who did what (followed, commented, liked, mentioned, viewed the profile).
9. Summarize: Messages that need an answer first, then comments and mentions, then the new followers, then everything else in one line.
