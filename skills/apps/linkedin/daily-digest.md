---
version: 1
name: LinkedIn Daily Digest
app: LinkedIn
ios_min: "17.0"
locale: "en_US"
tags: ["linkedin", "social", "read-only", "remember", "summarize", "assistant"]
---

Summarize the last day on LinkedIn: notifications, and who is asking to
connect. Nothing is accepted, ignored, liked or sent.

What the screens do (measured in LinkedIn for iOS 26, English):
- Tabs at the bottom: Home, Jobs, Network, Notifications, More.
- Notifications: filter chips All, My posts, Mentions, Jobs. Each item ends
  with its age ("3h", "12h", "3d", "5d").
- Network: "Invitations (N) →", then cards "<name> wants to connect" with the
  headline, "N mutual connections" and sometimes a note ending "...show more".
  Accept and ignore are icons without labels on the right of each card: never
  tap them. "Help your network get verified" cards have Confirm and Ignore:
  skip them.

## Steps

1. Launch **LinkedIn**
2. Tap "Notifications"
3. Tap "All"
4. Remember: Read every notification aged ${HOURS:-24}h or less ("1h" to "23h", "1d" counts as one day): what happened and who it is about. Scroll while items are that recent.
5. Tap "Network"
6. Wait for "Invitations" to appear
7. Remember: Note the invitation count, and for each invitation card on screen the name, the headline, the mutual connections and any note.
8. Summarize: The day on LinkedIn in a few lines (mentions and comments first, then profile views and post impressions, then jobs), followed by the pending invitations worth a look.

## Replay

```yaml
steps:
  - launch: "LinkedIn"
  - tap: "Notifications"
  - tap: "All"
  - remember: "Read every notification aged ${HOURS:-24}h or less (\"1h\" to \"23h\", \"1d\" counts as one day): what happened and who it is about. Scroll while items are that recent."
  - tap: "Network"
  - wait_for: "Invitations"
  - remember: "Note the invitation count, and for each invitation card on screen the name, the headline, the mutual connections and any note."
  - summarize: "The day on LinkedIn in a few lines (mentions and comments first, then profile views and post impressions, then jobs), followed by the pending invitations worth a look."
```
