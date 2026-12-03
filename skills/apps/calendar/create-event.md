---
version: 1
name: Create Calendar Event
app: Calendar
ios_min: "17.0"
locale: "en_US"
tags: ["calendar", "create", "assistant"]
---

Add an event to the iOS Calendar: title, day, start time and an optional
location. The event is saved only after the user says yes.

What the screens do (measured on iOS 26, English):
- Calendar opens on a month grid; "+" at the top right opens the Event form.
- The cursor is not in "Title" when the form opens: tap "Title" first.
- The start time is a wheel picker. Typing digits does nothing; tapping a
  visible row in a wheel selects it. Tap hour, minute and AM/PM rows until
  "Starts" shows ${EVENT_TIME}. The end time follows (start + 1 h).
- The date opens a month grid: tap the day number; "<" and ">" change month.
- Cancel is the X at the top left ("Discard Changes"); save is the checkmark at
  the top right.

## Steps

1. Launch **Calendar**
2. Wait for "Today" to appear
3. Tap "+"
4. Wait for "Title" to appear
5. Tap "Title"
6. Type "${EVENT_TITLE}"
7. Tap the date next to "Starts" (e.g. "Dec 2, 2026")
8. Remember: In the month grid, tap the day number of ${EVENT_DATE:-today}; use ">" for a later month. Then check that "Starts" shows that date.
9. Tap the time next to "Starts" (e.g. "8:00 PM")
10. Remember: Tap rows in the hour, minute and AM/PM wheels until "Starts" shows ${EVENT_TIME}. Read "Starts" after each tap.
11. If "${EVENT_LOCATION:-}" is not empty, tap "Location or Video Call" and type "${EVENT_LOCATION:-}"
12. Screenshot: "event_ready"
13. Remember: Show the user the title, date, time and location. Tap the checkmark at the top right only after they say yes; otherwise tap the X at the top left and then "Discard Changes".
