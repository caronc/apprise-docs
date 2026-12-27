---
title: "alerter"
description: "Display a timed notification on the Mac running Apprise and replace earlier alerts by group."

group: desktop
schemas:
  - alerter: insecure

has_local: true

sample_urls:
  - alerter://
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Install [alerter](https://github.com/vjeantet/alerter) on the Mac where Apprise runs. Use a signed-in desktop session on macOS 13 or later. No service account is required.

```bash
brew install vjeantet/tap/alerter
alerter --version
```

Apprise looks for `/opt/homebrew/bin/alerter` and then `/usr/local/bin/alerter`. Use a release with double-dash options such as `--message` and `--timeout`. Version 26.5 was tested.

Open **System Settings → Notifications → Terminal**. Enable notifications and choose a visible alert style. For a notification that stays on screen until the timer expires, choose a persistent style. By default, alerter uses Terminal as the sender.

## Syntax

- `alerter://`
- `alerter://?timeout=10&image=no`
- `alerter://?subtitle=Nightly%20build&group=build&close=Dismiss`

Apprise waits for a click, dismissal or timeout. A normal timer expiration counts as success. A successful exit cannot tell you whether someone saw the alert.

## Parameter Breakdown

| Variable | Required | Description                                                                                                     |
| -------- | -------- | --------------------------------------------------------------------------------------------------------------- |
| timeout  | No       | Display time in whole seconds from 1 to 60. Defaults to 15.                                                     |
| subtitle | No       | Text below the title. Encode spaces as `%20`.                                                                   |
| sound    | No       | Name of a macOS sound such as `Glass`, or `default`. Omit to request no sound.                                  |
| group    | No       | Replace an existing notification with the same group ID. Use a distinct ID per job. The name `ALL` is reserved. |
| image    | No       | Request the local Apprise icon for the notification type when available. Defaults to `yes`.                     |
| close    | No       | Label requested for the close button. macOS controls how buttons appear.                                        |
| rto      | No       | Additional time allowed for alerter to start and exit, in seconds. Defaults to 4.                               |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Display a quiet alert for up to ten seconds.

```bash
apprise -t "Build complete" -b "All tests passed." 'alerter://?timeout=10&image=no'
```

Report a backup result with a subtitle, sound and replacement group.

```bash
apprise -n success -t "Backup complete" -b "Files copied." 'alerter://?timeout=15&subtitle=Nightly%20backup&sound=Glass&group=backup&close=Dismiss'
```

## Troubleshooting

If the command succeeds but no banner appears, check Terminal's notification permissions, alert style and Focus settings. A temporary banner can disappear before the timer expires.

The alert appears in the local macOS desktop session. Running Apprise inside a Linux container cannot display an alert on a separate Mac through this URL.
