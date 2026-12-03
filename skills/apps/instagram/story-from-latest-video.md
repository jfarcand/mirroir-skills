---
version: 1
name: Story from the Latest Video
app: Instagram
ios_min: "17.0"
locale: "en_US"
tags: ["instagram", "story", "photos", "assistant"]
---

Prepare an Instagram story from the newest video in Photos, with an optional
caption. The story is published only after the user says yes.

What the screens do (measured on iOS 26, English):
- On the feed, "Your story" is at the top left. When a story is already live,
  tapping it PLAYS that story; tap the small "+" on the profile picture at the
  top left of the viewer to add a new one.
- "Add to story" opens a gallery on "Recents". Videos are the tiles with a
  duration ("0:42"); tiles marked "∞" are Live Photos. The newest video is the
  first duration tile in reading order.
- A video opens a trim screen (Back / Done); "Done" opens the editor: X at the
  top left, text ("Aa"), stickers and music down the right, "Add a caption..."
  at the bottom, then "Your story", "Close Friends" and an arrow.
- Tapping "Your story" in the editor PUBLISHES at once. The X closes the
  editor without a prompt and publishes nothing.

## Steps

1. Launch **Instagram**
2. Wait for "Your story" to appear
3. Tap "Your story"
4. If "Add to story" is not visible, tap the "+" on the profile picture at the top left
5. Wait for "Add to story" to appear
6. Remember: Find the first tile with a duration (e.g. '0:42') in the "Recents" grid; that is the newest video. Tap it.
7. Wait for "Done" to appear
8. Tap "Done"
9. Wait for "Add a caption" to appear
10. If "${CAPTION:-}" is not empty, tap "Add a caption..." and type "${CAPTION:-}"
11. Screenshot: "story_ready"
12. Remember: Show the user the story. Tap "Your story" only after they say yes; it publishes at once. Otherwise tap the X at the top left, then the X of the gallery.
