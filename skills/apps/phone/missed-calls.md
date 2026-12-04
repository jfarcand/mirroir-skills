---
version: 1
name: Missed Calls
app: Phone
ios_min: "17.0"
locale: "en_US"
tags: ["phone", "read-only", "remember", "assistant"]
---

List the missed calls, and call one back only when the user says yes.

What the screens do (measured on iOS 26, English): Phone opens on Recents with
an "All" / "Missed" filter at the top. Tapping a name row DIALS AT ONCE; the
"i" at the right end of a row opens its details instead. Never tap a row
without the user's yes.

## Steps

1. Launch **Phone**
2. Wait for "Missed" to appear
3. Tap "Missed"
4. Remember: Read each missed call: the name or number, the time or day, and whether it was a phone or FaceTime call.
5. Summarize: The missed calls, newest first.
6. Remember: To call one back, name the call and wait for the user's yes, then tap that row. Without a yes, tap "All" to restore the list and stop.

## Replay

```yaml
steps:
  - launch: "Phone"
  - wait_for: "Missed"
  - tap: "Missed"
  - remember: "Read each missed call: the name or number, the time or day, and whether it was a phone or FaceTime call."
  - summarize: "The missed calls, newest first."
  - remember: "To call one back, name the call and wait for the user's yes, then tap that row. Without a yes, tap \"All\" to restore the list and stop."
```
