---
version: 1
name: Be My DJ
app: Spotify
ios_min: "17.0"
locale: "en_US"
tags: ["spotify", "music", "playlist", "assistant"]
---

Ask the user for a vibe, pick a few tracks that fit it, build a Spotify
playlist from them and start it. The playlist is created only after the user
approves the track list.

What the screens do (measured in Spotify for iOS 26, English):
- Tabs at the bottom: Home, Search, Your Library, Create. Tap a tab's icon,
  just above its label; tapping the label alone can do nothing.
- Search: tap "What do you want to listen to?" and type "title artist".
  Results show as you type. Do not press Escape: it closes the search.
- Each song row ends with "•••" and a ⊕. The ⊕ saves the song to Liked Songs;
  the "•••" opens a menu with "Add to playlist".
- "Add to playlist" opens "Save in": "New playlist", "Find playlist", then the
  user's playlists, with "Cancel" and "Done".
- "New playlist" opens "Give your playlist a name" with the track title
  filled in and selected, so typing replaces it; "Create" makes it. The X at
  the top right goes back to "Save in" without creating anything.
- Avoid the Create tab: Spotify keeps reopening a share sheet with contacts
  after it.

## Steps

1. Remember: Ask the user what they want to hear (an artist, a mood, a moment). Choose ${TRACK_COUNT:-5} tracks that fit and a short playlist name made of letters and spaces, and show the list. Go on only after they approve it.
2. Launch **Spotify**
3. Tap the Search tab icon, above the "Search" label
4. Wait for "What do you want to listen to?" to appear
5. Tap "What do you want to listen to?"
6. Type "{track_1}"
7. Remember: Find the song row for {track_1} (it says 'Song •' under the title) and tap the "•••" at its right, not the ⊕.
8. Tap "Add to playlist"
9. Tap "New playlist"
10. Wait for "Give your playlist a name" to appear
11. Type "{playlist_name}"
12. Tap "Create"
13. Remember: For each other track: tap the search field, clear it, type "title artist", tap the song row's "•••", "Add to playlist", tap {playlist_name} under "Save in", then "Done".
14. Remember: Open {playlist_name} from "Your Library" and tap its big green play button (it has no text) to start it.
15. Screenshot: "playlist_playing"
