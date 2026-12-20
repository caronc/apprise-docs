---
title: "swiftDialog"
description: "Show a timed dialog or a Notification Center alert on the Mac running Apprise."

group: desktop
schemas:
  - swiftdialog: insecure

has_local: true

sample_urls:
  - swiftdialog://
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Install [swiftDialog](https://github.com/swiftDialog/swiftDialog) on the Mac where you run Apprise. You need a signed-in desktop session. No service account is required.

```bash
brew install --cask swiftdialog
```

Check that `/usr/local/bin/dialog --version` prints the installed version. For Notification Center alerts, allow swiftDialog notifications in System Settings when prompted.

## Syntax

- `swiftdialog://`
- `swiftdialog://_/?timer=10`
- `swiftdialog://_/?mode=notification`

A dialog shows an icon for the notification type. Apprise waits until you dismiss it or the timer expires. Both outcomes count as successful delivery. Choose `mode=notification` to send a macOS notification without waiting for dismissal.

## Parameter Breakdown

| Variable | Required | Description                                                                                    |
| -------- | -------- | ---------------------------------------------------------------------------------------------- |
| mode     | No       | Use `dialog` (default) or `notification`.                                                      |
| timer    | No       | Seconds before the dialog closes, from 1 to 300. Defaults to 15. Ignored in notification mode. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Show a backup result for up to 10 seconds.

```bash
apprise -n success -t "Backup complete" -b "All files were copied." 'swiftdialog://_/?timer=10'
```

Send a short alert to Notification Center.

```bash
apprise -t "Build finished" -b "Tests passed." 'swiftdialog://_/?mode=notification'
```

## Troubleshooting

The URL targets the local Mac. If Apprise runs on a Linux server, run a separate receiver on your Mac to display the alert. If a notification is missing, check notification permissions and Focus settings on that Mac.
