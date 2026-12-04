---
version: 1
name: List Today's Reminders
app: Reminders
ios_min: "17.0"
locale: "en_US"
tags: ["reminders", "read-only", "remember", "assistant"]
---

Read the reminders due today, or the scheduled ones. Nothing is changed.

What the screens do (measured on iOS 26, English): the home shows the smart
lists Today, Scheduled, All, Flagged, Urgent and Completed, each with a count.

## Steps

1. Launch **Reminders**
2. Wait for "My Lists" to appear
3. Tap "${REMINDER_LIST:-Today}"
4. Remember: Read every reminder shown, with its due time and list. Scroll if the list continues past the screen.
5. Screenshot: "reminders"

## Replay

```yaml
steps:
  - launch: "Reminders"
  - wait_for: "My Lists"
  - tap: "${REMINDER_LIST:-Today}"
  - remember: "Read every reminder shown, with its due time and list. Scroll if the list continues past the screen."
  - screenshot: "reminders"
```
