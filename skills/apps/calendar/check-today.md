---
version: 1
name: Read Today's Schedule
app: Calendar
ios_min: "17.0"
locale: "en_US"
tags: ["calendar", "read-only", "remember", "assistant"]
---

Read the events of today, or of another day this month, from the iOS
Calendar. Nothing is changed.

What the screens do (measured on iOS 26, English): Calendar opens on a month
grid with the selected day's events listed below it; "Today" is at the bottom
left. Tapping a day number in the grid lists that day's events.

## Steps

1. Launch **Calendar**
2. Wait for "Today" to appear
3. Tap "Today"
4. If "${DAY:-}" is not empty, tap the day number "${DAY:-}" in the month grid
5. Remember: Read every event listed below the month grid: its title and its start and end times. Say so when the day has none.
6. Screenshot: "schedule"
