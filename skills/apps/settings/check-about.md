---
version: 1
name: Read Device Info
app: Settings
ios_min: "17.0"
locale: "en_US"
tags: ["settings", "device-info", "read-only", "remember"]
---

Navigate to Settings > General > About and extract device information. The AI reads model name, iOS version, and storage from the screen — useful for automated inventory or support tickets.

## Steps

1. Launch **Settings**
2. Wait for "General" to appear
3. Tap "General"
4. Wait for "About" to appear
5. Tap "About"
6. Wait for "Model Name" to appear
7. Remember: Read the device model name, iOS version, and available storage capacity.
8. Verify "Model Name" is visible
9. Screenshot: "device_info"

## Replay

```yaml
steps:
  - launch: "Settings"
  - wait_for: "General"
  - tap: "General"
  - wait_for: "About"
  - tap: "About"
  - wait_for: "Model Name"
  - remember: "Read the device model name, iOS version, and available storage capacity."
  - assert_visible: "Model Name"
  - screenshot: "device_info"
```
