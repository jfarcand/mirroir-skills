<p align="center">
  <img src="https://raw.githubusercontent.com/jfarcand/mirroir-mcp/main/website/public/mirroir-wordmark.svg" alt="mirroir-mcp" width="128" />
</p>

# mirroir-skills

Community marketplace of **patterns** and **skills** for [mirroir-mcp](https://github.com/jfarcand/mirroir-mcp) — AI-driven automation for real iOS devices.

## Patterns vs Skills

mirroir uses two complementary concepts:

- **Patterns** (declarative) — teach mirroir what iOS apps look like and how they behave. Read-only knowledge.
- **Skills** (imperative) — step-by-step flows the AI executes. Actions.

Patterns come in three scales — same concept, different granularity:

| Scale | What it describes | Location |
|-------|------------------|----------|
| **Element patterns** | Row-level UI components (table rows, tab bars, buttons) | `patterns/elements/` |
| **Screen patterns** | Screen archetypes from element composition (dashboard, feed) | `patterns/screens/` |
| **App patterns** | App-level structure, obstacles, skip lists (APP.md) | `patterns/apps/` |

```
mirroir-skills/
├── patterns/
│   ├── elements/    # 34 iOS UI element definitions
│   ├── screens/     # 7 screen archetype recipes
│   └── apps/        # APP.md app descriptions
├── skills/
│   ├── apps/        # Per-app automation flows
│   ├── workflows/   # Cross-app sequences
│   └── testing/     # Test flows
└── legacy/          # Old YAML skills (deterministic runners)
```

## APP.md — Describe Your App

The most impactful thing you can contribute is an APP.md for your favorite iOS app. Tell mirroir what the app is, where the dangers are, and what obstacles to expect:

```markdown
---
version: 1
app: Santé
locale: fr_CA
archetype: dashboard
obstacle_mode: auto
---

## Structure
Dashboard with 4 tabs: Résumé, Partage, Parcourir, Profil.

## Résumé Tab
- Summary cards for health metrics that drill down to charts

## Obstacles
- Health Access permission → tap "Autoriser"
- Notification permission → tap "Ne pas autoriser"

## Skip
- Supprimer les données de Santé
- Réinitialiser
```

The `archetype` field tells mirroir how the app navigates (`dashboard`, `social-feed`, `settings-list`, `content-grid`, `conversation-list`, `utility-display`, `detail-form`). Obstacles are auto-dismissed during exploration. Skip elements are never tapped. Structure is injected into generated skills as AI context.

## What Are Skills?

Skills describe multi-step iOS automation as **intents**, not scripts. Steps like "Tap Email" don't hardcode coordinates — the AI finds elements via OCR and adapts to screen layout, localization, and unexpected dialogs.

The primary format is **SKILL.md** — markdown files with YAML front matter:

```markdown
---
version: 1
name: Send Slack Message
app: Slack
tags: ["slack", "messaging"]
---

Send a direct message to a contact in Slack.

## Steps

1. Launch **Slack**
2. Wait for "Home" to appear
3. Tap "Direct Messages"
4. Tap "${RECIPIENT}"
5. Tap "Message"
6. Type "${MESSAGE:-Hey, just checking in!}"
7. Press **Return**
8. Screenshot: "message_sent"
```

<details>
<summary>Legacy YAML format (used by <code>mirroir test</code> and <code>mirroir compile</code>)</summary>

```yaml
name: Send Slack Message
app: Slack
description: Send a direct message to a contact in Slack

steps:
  - launch: "Slack"
  - wait_for: "Home"
  - tap: "Direct Messages"
  - tap: "${RECIPIENT}"
  - tap: "Message"
  - type: "${MESSAGE:-Hey, just checking in!}"
  - press_key: "return"
  - screenshot: "message_sent"
```

YAML files live in the `legacy/` directory. They are used by the deterministic `mirroir test` and `mirroir compile` CLI tools which require structured step definitions. Use `mirroir migrate` to convert YAML to SKILL.md format.

</details>

## Installation

### Claude Code

The skills plugin is listed in the `mirroir` marketplace, next to the mirroir-mcp server plugin:

```bash
claude plugin marketplace add jfarcand/mirroir-mcp
claude plugin install skills@mirroir
```

### GitHub Copilot CLI

```bash
copilot plugin marketplace add jfarcand/mirroir-skills
copilot plugin install skills@mirroir-skills
```

Both install the [SKILL.md](.claude/skills/skills/SKILL.md) which teaches the AI how to interpret and execute skill steps.

### Manual (all other clients)

Clone into your global skills directory:

```bash
git clone https://github.com/jfarcand/mirroir-skills ~/.mirroir-mcp/skills
```

Or into a project-local directory:

```bash
git clone https://github.com/jfarcand/mirroir-skills .mirroir-mcp/skills
```

Both paths are scanned recursively by `list_skills`.

## Available Skills

### Personal assistant

What an agent can do for you on your own iPhone, through the apps already
signed in on it. Each skill was walked on a real iPhone (iOS 26, English).
Anything that sends, posts, saves or calls stops and waits for your yes.

| Ask your agent to… | Skill |
|---|---|
| Read today's schedule | [calendar/check-today](skills/apps/calendar/check-today.md) |
| Create a calendar event | [calendar/create-event](skills/apps/calendar/create-event.md) |
| Add a reminder | [reminders/add-reminder](skills/apps/reminders/add-reminder.md) |
| List today's reminders | [reminders/list-today](skills/apps/reminders/list-today.md) |
| Summarize unread mail | [mail/read-unread](skills/apps/mail/read-unread.md) |
| Reply to an email | [mail/reply](skills/apps/mail/reply.md) |
| Find mail from a sender | [mail/search-sender](skills/apps/mail/search-sender.md) |
| Summarize unread texts | [messages/read-unread](skills/apps/messages/read-unread.md) |
| Reply to a conversation | [messages/reply](skills/apps/messages/reply.md) |
| List missed calls, call one back | [phone/missed-calls](skills/apps/phone/missed-calls.md) |
| Write a note | [notes/create-note](skills/apps/notes/create-note.md) |
| Travel time to a place | [maps/save-directions](skills/apps/maps/save-directions.md) |
| Today's weather and forecast | [weather/check-forecast](skills/apps/weather/check-forecast.md) |
| Post a story from your latest video | [instagram/story-from-latest-video](skills/apps/instagram/story-from-latest-video.md) |
| Be my DJ: build a playlist and play it | [spotify/be-my-dj](skills/apps/spotify/be-my-dj.md) |
| Catch up on WhatsApp | [whatsapp/catch-up](skills/apps/whatsapp/catch-up.md) |
| Reply on WhatsApp | [whatsapp/reply](skills/apps/whatsapp/reply.md) |
| LinkedIn digest: notifications and invitations | [linkedin/daily-digest](skills/apps/linkedin/daily-digest.md) |
| TikTok inbox: followers, comments, messages | [tiktok/inbox-catch-up](skills/apps/tiktok/inbox-catch-up.md) |
| TikTok feed: the next videos, summarized | [tiktok/feed-digest](skills/apps/tiktok/feed-digest.md) |
| What my Strava friends did yesterday | [strava/friends-yesterday](skills/apps/strava/friends-yesterday.md) |
| Today's rings, steps and workouts | [fitness/today-summary](skills/apps/fitness/today-summary.md) |
| Food delivery deals near me | [doordash/deals](skills/apps/doordash/deals.md) |
| Car status: diagnostics, recalls, service | [mysubaru/vehicle-status](skills/apps/mysubaru/vehicle-status.md) |
| Morning briefing: weather, agenda, mail | [workflows/morning-briefing](skills/workflows/morning-briefing.md) |
| Tell me when someone leaves a place | [workflows/find-my-left-place](skills/workflows/find-my-left-place.md) |

### App Skills

| Skill | Description |
|-------|-------------|
| `skills/apps/appstore/install-app` | Search for an app in the App Store and install it |
| `skills/apps/clock/set-alarm` | Create a new alarm |
| `skills/apps/clock/set-timer` | Start a countdown timer and verify it's running |
| `skills/apps/mail/email-triage` | Check inbox for unread email — archive or flag based on content |
| `skills/apps/mail/batch-archive` | Archive all unread emails in a loop until inbox is empty |
| `skills/apps/photos/share-recent` | Long-press a recent photo and share it via Messages |
| `skills/apps/settings/check-about` | Extract device model, iOS version, and storage via `remember` |
| `skills/apps/settings/check-about-fr` | Same as check-about but for French locale (Réglages) |
| `skills/apps/settings/list-apps` | List installed apps with sizes from iPhone Storage |
| `skills/apps/settings/uninstall-app` | Remove an app via Settings > General > iPhone Storage |
| `skills/apps/slack/send-message` | Send a DM to a contact |
| `skills/apps/slack/check-unread` | Read unread notifications with channel names and message previews |
| `skills/apps/weather/add-city` | Add a city to Weather |

### Testing

| Skill | Description |
|-------|-------------|
| `skills/testing/expo-go/login-flow` | Test login with conditional branching for signup vs existing account |
| `skills/testing/expo-go/shake-debug-menu` | Open React Native debug menu via shake |
| `skills/testing/expo-go/qa-smoke-pack` | Visual regression test — screenshot key screens and use `remember` to detect UI anomalies |

### Workflows

| Skill | Description |
|-------|-------------|
| `skills/workflows/commute-eta-notify` | Get ETA from Waze, send it to your boss via Messages |
| `skills/workflows/standup-autoposter` | Read today's meetings from Calendar, post standup to Slack |

Workflows demonstrate **cross-app data extraction** — the AI reads dynamic content from one app and composes it into actions in another. This is something only an AI executor can do.

## Variable Substitution

Skills use `${VAR}` placeholders resolved from environment variables. Use `${VAR:-default}` for fallback values.

```bash
# Set credentials for testing skills
export TEST_EMAIL=user@example.com
export TEST_PASSWORD=secret

# Or use direnv
echo 'export TEST_EMAIL=user@example.com' >> .envrc
direnv allow
```

Unresolved variables without defaults are left as-is — the AI will ask for values before proceeding.

## Conditions

Skills support branching with `condition` steps. The AI checks the screen and executes the matching branch:

```yaml
steps:
  - launch: "Mail"
  - wait_for: "Inbox"
  - condition:
      if_visible: "Unread"
      then:
        - tap: "Unread"
        - tap: "Archive"
        - assert_visible: "Archived"
      else:
        - screenshot: "empty_inbox"
```

A condition step has:
- **`if_visible`** or **`if_not_visible`** — the label to check on screen
- **`then`** (required) — steps to run when the condition is true
- **`else`** (optional) — steps to run when the condition is false

Steps inside branches are regular steps, including nested conditions. See `skills/apps/mail/email-triage.md` for a full example.

## Repeats

Skills support loops with `repeat` steps. The AI checks a screen condition before each iteration:

```yaml
steps:
  - launch: "Mail"
  - wait_for: "Inbox"
  - repeat:
      while_visible: "Unread"
      max: 10
      steps:
        - tap: "Unread"
        - tap: "Archive"
        - tap: "< Back"
        - wait_for: "Inbox"
```

A repeat step has:
- **Loop mode** (exactly one): `while_visible`, `until_visible`, or `times`
- **`max`** (required) — safety bound to prevent infinite loops
- **`steps`** (required) — steps to run each iteration

See `skills/apps/mail/batch-archive.md` for a full example.

## Migration from YAML

The `mirroir migrate` command converts YAML skills to SKILL.md format:

```bash
mirroir migrate apps/settings/check-about.yaml           # single file
mirroir migrate --dir ../iphone-mirroir-skills/apps       # entire directory
mirroir migrate --dry-run apps/mail/email-triage.yaml     # preview without writing
```

Legacy YAML files live in the `legacy/` directory and remain accessible for the deterministic `mirroir test` and `mirroir compile` CLI tools.

## Validation

Run the validation script to check all skills for required fields, valid metadata, and correct variable syntax:

```bash
python3 scripts/validate-skills.py
```

This validates SKILL.md files (in `skills/`) and legacy YAML files (in `legacy/`). APP.md files are patterns, not skills, and are skipped. It runs automatically on push and PR via GitHub Actions.

## Contributing

Contributions are welcome! By submitting a pull request or patch, you agree to the [Contributor License Agreement](CLA.md). Your Git commit metadata (name and email) serves as your electronic signature — no separate form to sign.

The CLA ensures the project can be maintained long-term under a consistent license. You retain full ownership of your contributions — the CLA simply grants the maintainer the right to distribute them as part of the project.

### How to contribute

1. Fork this repository
2. Create your file in the appropriate directory:
   - `patterns/apps/<app-name>/APP.md` — describe an app (structure, obstacles, archetype)
   - `patterns/elements/` — element patterns for new UI components
   - `patterns/screens/` — screen archetype recipes
   - `skills/apps/<app-name>/` — single-app automation
   - `skills/testing/<framework>/` — mobile testing and QA
   - `skills/workflows/` — multi-app sequences that extract data across apps
3. Use the SKILL.md format:
   ```markdown
   ---
   version: 1
   name: Human-readable name
   app: App Name
   ios_min: "17.0"
   locale: "en_US"
   tags: ["app-name", "category", "action-type"]
   ---

   What this skill does.

   ## Steps

   1. Launch **App Name**
   2. Wait for "Expected Element" to appear
   3. Tap "Element Label"
   4. Type "${VAR:-sensible default}"
   5. Verify "Success Indicator" is visible
   6. Screenshot: "result"
   ```
4. Use `${VAR:-default}` for configurable values, never hardcode credentials
5. Include at least one "Verify" step so the skill is self-verifying
6. Submit a pull request

## License

Apache 2.0 — see [LICENSE](LICENSE). See [CLA](CLA.md) for contributor terms.
