---
version: 1
name: Today's Activity Summary
app: Fitness
ios_min: "17.0"
locale: "en_US"
tags: ["fitness", "health", "read-only", "remember", "summarize", "assistant"]
---

Read today's numbers from the Fitness app: Move ring, steps, distance, the
latest workout and the week's running distance. Nothing is changed.

What the screens do (measured on iOS 26, English): the Summary tab fits on one
screen. "Activity Ring" shows Move as "416/360 CAL"; "Steps" and "Step
Distance" show "Today"; "Sessions" shows the latest workout and the app that
recorded it; "Running" shows "Weekly Distance" and "Today: …"; "Trends"
follows below. OCR can read the unit KM as the Cyrillic "км": it means km.
The Sharing tab may only offer "Get Started": do not tap it.

## Steps

1. Launch **Fitness**
2. Tap "Summary"
3. Wait for "Activity Ring" to appear
4. Remember: Read the Move value and goal, today's steps and step distance, the latest session (type, distance, day), the weekly running distance, and the Trends arrows (up or down for each metric).
5. Summarize: Today in three lines: the Move ring (closed or how much is left), steps and distance, and the latest workout, then one line on the trends.

## Replay

```yaml
steps:
  - launch: "Fitness"
  - tap: "Summary"
  - wait_for: "Activity Ring"
  - remember: "Read the Move value and goal, today's steps and step distance, the latest session (type, distance, day), the weekly running distance, and the Trends arrows (up or down for each metric)."
  - summarize: "Today in three lines: the Move ring (closed or how much is left), steps and distance, and the latest workout, then one line on the trends."
```
