---
version: 1
name: Add Reminder
app: Reminders
ios_min: "17.0"
locale: "en_US"
tags: ["reminders", "create", "assistant"]
---

Add a reminder, with an optional date and time, to the iOS Reminders app. The
reminder is added only after the user says yes.

What the screens do (measured on iOS 26, English): the home shows Today,
Scheduled, All, Flagged, Urgent, Completed and "My Lists"; "+" at the bottom
right opens "New Reminder" with the cursor in "Title". The "Date" and "Time"
rows are switches that open pickers. Cancel is the X at the top left
("Discard Changes"); add is the checkmark at the top right. If launching
leaves Spotlight open on the Reminders result, press Home and launch again.

## Steps

1. Launch **Reminders**
2. Wait for "My Lists" to appear
3. Tap "+"
4. Wait for "New Reminder" to appear
5. Type "${REMINDER}"
6. If "${REMINDER_DATE:-}" is not empty, turn on "Date" and pick ${REMINDER_DATE:-} in the calendar that opens
7. If "${REMINDER_TIME:-}" is not empty, turn on "Time" and set ${REMINDER_TIME:-} in the wheels by tapping their rows
8. Screenshot: "reminder_ready"
9. Remember: Show the user the reminder. Tap the checkmark at the top right only after they say yes; otherwise tap the X at the top left and then "Discard Changes".
