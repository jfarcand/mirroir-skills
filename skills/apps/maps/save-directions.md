---
version: 1
name: Travel Time to a Place
app: Maps
ios_min: "17.0"
locale: "en_US"
tags: ["maps", "navigation", "read-only", "remember", "assistant"]
---

Find a place in Apple Maps and read how long it takes to get there by car,
and how far it is. Nothing is started.

What the screens do (measured on iOS 26, English): the search field sits on
the bottom sheet with the placeholder "Apple Maps". Typing a place and
pressing Return opens the top result's place card, which shows the drive time
on a button (e.g. "43 mins") and the "Distance" (e.g. "66 km"), so Directions
need not be opened.

## Steps

1. Launch **Maps**
2. Wait for "Apple Maps" to appear
3. Tap "Apple Maps"
4. Type "${DESTINATION}"
5. Press **Return**
6. Wait for "Distance" to appear
7. Remember: Read the place's name and address, the drive time and the distance from the place card. If the card shows another place than ${DESTINATION}, say so.
8. Screenshot: "travel_time"

## Replay

```yaml
steps:
  - launch: "Maps"
  - wait_for: "Apple Maps"
  - tap: "Apple Maps"
  - type: "${DESTINATION}"
  - press_key: "return"
  - wait_for: "Distance"
  - remember: "Read the place's name and address, the drive time and the distance from the place card. If the card shows another place than ${DESTINATION}, say so."
  - screenshot: "travel_time"
```
