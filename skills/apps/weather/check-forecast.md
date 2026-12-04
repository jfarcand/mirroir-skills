---
version: 1
name: Read Weather Forecast
app: Weather
ios_min: "17.0"
locale: "en_US"
tags: ["weather", "read-only", "remember", "assistant"]
---

Read the current weather and the next days' forecast for the location the
Weather app shows first. Nothing is changed.

What the screens do (measured on iOS 26, English): the first screen shows the
location, the conditions (e.g. "Partly Cloudy"), today's high and low
("H:3° L:-6°"), an hourly row, and below it one row per day with the chance of
precipitation and the low and high. If launching by name fails, the Weather
icon is usually on the first Home Screen page.

## Steps

1. Launch **Weather**
2. Wait for "H:" to appear
3. Remember: Read the location, the current temperature and conditions, and today's high and low.
4. Remember: Read the next hours from the hourly row, and each day's conditions, chance of precipitation, low and high.
5. Screenshot: "forecast"

## Replay

```yaml
steps:
  - launch: "Weather"
  - wait_for: "H:"
  - remember: "Read the location, the current temperature and conditions, and today's high and low."
  - remember: "Read the next hours from the hourly row, and each day's conditions, chance of precipitation, low and high."
  - screenshot: "forecast"
```
