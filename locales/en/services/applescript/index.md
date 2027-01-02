---
title: "AppleScript"
description: "Display a local macOS notification with an optional subtitle and sound using the built-in AppleScript interpreter."

group: desktop
schemas:
  - applescript: insecure

has_local: true

sample_urls:
  - applescript://
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Run Apprise in a signed-in macOS desktop session. The [AppleScript display notification command](https://developer.apple.com/library/archive/documentation/LanguagesUtilities/Conceptual/MacAutomationScriptingGuide/DisplayNotifications.html) uses the built-in `/usr/bin/osascript` interpreter. No service account or additional notification utility is required.

Notifications appear on the Mac running Apprise. A Linux container cannot target another computer with this URL.

## Syntax

- `applescript://`
- `applescript://?subtitle=Nightly%20backup&sound=Glass`

## Parameter Breakdown

| Variable | Required | Description                                                                                           |
| -------- | -------- | ----------------------------------------------------------------------------------------------------- |
| subtitle | No       | Text between the title and message. URL-encode spaces and special characters.                         |
| sound    | No       | Name of a macOS sound, such as `Glass` or `Frog`. Omit this option to request no sound.               |
| rto      | No       | Seconds to wait for the interpreter to finish. Defaults to 10. This does not control banner duration. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

```bash
apprise -t "Backup" -b "Backup completed" "applescript://"

apprise -t "Backup" -b "Check the backup log" \
  "applescript://?subtitle=Nightly%20backup&sound=Glass"
```

## Troubleshooting

A successful result means the interpreter completed. To check a missing banner, review the sender in System Settings → Notifications, Focus and Notification Center. macOS controls the sender identity and how long the banner stays visible.

For a custom icon or a click-to-open URL, see [macOS Desktop Notifications](/services/macosx/).
