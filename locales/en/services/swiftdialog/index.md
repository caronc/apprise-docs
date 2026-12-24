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
- `swiftdialog://?mode=dialog`
- `swiftdialog://?mode=dialog&timer=10`

By default, Apprise posts the message to Notification Center and moves on. Choose `mode=dialog` to show a window with an icon for the notification type instead. Apprise then waits until you dismiss it or the timer expires. Both outcomes count as successful delivery.

## Parameter Breakdown

| Variable | Required | Description                                                                                        |
| -------- | -------- | -------------------------------------------------------------------------------------------------- |
| mode     | No       | Use `notification` (default) or `dialog`.                                                          |
| timer    | No       | Seconds before the dialog closes, from 1 to 45. Defaults to 15. Only used by dialogs.              |
| rto      | No       | Extra seconds Apprise waits for swiftDialog to finish, on top of the dialog timer. Defaults to 30. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Show a backup result for up to 10 seconds.

```bash
apprise -n success -t "Backup complete" -b "All files were copied." 'swiftdialog://?mode=dialog&timer=10'
```

Send a short alert to Notification Center.

```bash
apprise -t "Build finished" -b "Tests passed." swiftdialog://
```

## Troubleshooting

The URL targets the local Mac. If Apprise runs on another computer, run [Apprise Server](/services/apprise_api/) on your Mac with a `swiftdialog://` URL saved in it, then notify it with an `apprise://` URL. If a notification is missing, check notification permissions and Focus settings on that Mac.

:::note
Apprise Server turns this service off by default so that callers cannot open windows or alerts on the server's own desktop. Remove `swiftdialog` from `APPRISE_DENY_SERVICES` to use it there.
:::
