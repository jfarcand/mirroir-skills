---
version: 1
name: TikTok Feed Digest
app: TikTok
ios_min: "17.0"
locale: "en_US"
tags: ["tiktok", "social", "video", "read-only", "remember", "summarize", "assistant"]
---

Go through the next videos of a TikTok feed (For You by default, or
Following) and summarize them: who posted, what it is about, how popular.
Nothing is liked, followed, commented or shared.

What the screens do (measured in TikTok for iOS 26, English, on an iPhone 16):
- The feed tabs sit at the top: LIVE, Community, Nearby, Following, For You.
  OCR often reads them as one line, so tapping the text "For You" can land
  on Following: tap the tab by its place instead. The active tab is
  underlined.
- Each video shows the creator and the caption at the bottom left ("… more",
  "See translation"), and the like, comment, save and share counts down the
  right edge. Sponsored videos carry "Ad" and a "Shop now" or "Learn more"
  button: never tap it.
- A video pages to the next one only on a real flick: the swipe tool, from
  about 85% to 10% of the screen height, with `duration_ms` 150. A slower
  swipe moves the video and lets it spring back. Five flicks in a row paged
  five videos.
- If no flick moves the feed at all, iPhone Mirroring has gone stale:
  restart it, then go on.
- Captions mix languages; "See translation" is not needed for the summary.

## Steps

1. Launch **TikTok**
2. If "For You" is not visible at the top, press back
3. Tap the ${FEED:-For You} tab at the top: For You is the rightmost tab, just left of the search icon; Following is the one before it. Check the tab is underlined before going on.
4. Remember: Read the creator, the caption, the like and comment counts, and whether it is an "Ad". Look at the screenshot to say in a few words what the video shows.
5. Remember: Flick to the next video: swipe from about 85% to 10% of the screen height with duration_ms 150. Check that the creator changed; if the same video is still there, flick once more. Repeat step 4 and this step until ${COUNT:-10} videos are read.
6. Summarize: The videos, one line each (creator, what it shows, likes), ads counted but not listed, then the two or three that stand out.
