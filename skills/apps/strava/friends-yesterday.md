---
version: 1
name: Friends' Activities Yesterday
app: Strava
ios_min: "17.0"
locale: "en_US"
tags: ["strava", "fitness", "friends", "read-only", "remember", "summarize", "assistant"]
---

Summarize what the athletes the user follows did yesterday on Strava: who
went out, what they did, how far and how long. Nothing is changed and no
kudos is given.

What the screens do (measured in Strava for iOS 26, English):
- Home is the feed. Each activity card shows the athlete, a date line
  ("Today at 7:20 PM • Strava App", "Yesterday at 7:01 AM • Garmin vívoactive 5",
  "November 30, 2026 at 8:03 AM • Garmin"), the place, the title, then
  Distance / Time / Pace or Elev Gain, and "N gave kudos".
- The feed is ranked, not in time order: yesterday's cards are mixed with
  today's and older ones. On a busy feed the first "Yesterday" card came after
  about 24 swipes.
- Suggestion cards ("Explore these popular routes near you", "Set a Goal",
  "Local Legend") sit between activities: skip them.
- Strava reopens where the feed was left; tapping "Home" a second time goes
  back to the top ("Your Weekly Snapshot").
- Never tap the kudos or comment buttons.

## Steps

1. Launch **Strava**
2. Tap "Home"
3. If "Your Weekly Snapshot" is not visible, tap "Home" again to go back to the top of the feed
4. Remember: Scroll the feed down, one swipe at a time, up to ${MAX_SWIPES:-60} swipes. For every card whose date line starts with "Yesterday at", note the athlete, the activity title and type, the distance, the time and the place. Stop early once ${OLDER_IN_A_ROW:-6} activity cards in a row carry a date older than yesterday.
5. Summarize: Who was active yesterday, one line each (athlete, activity, distance, time), then the totals and anything that stands out (the longest effort, a new place).
