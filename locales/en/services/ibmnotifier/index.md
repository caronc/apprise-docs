---
title: "IBM Notifier"
description: "Show a Notification Center banner or a timed pop-up on the Mac running Apprise."

group: desktop
schemas:
  - ibmnotifier: insecure

has_local: true

sample_urls:
  - ibmnotifier://
  - ibmnotifier://?mode=popup&timer=10
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Install [IBM Notifier](https://github.com/IBM/mac-ibm-notifications/releases) as `/Applications/IBM Notifier.app` on the Mac where you run Apprise. Run Apprise in a signed-in desktop session. No service account or API key is needed.

For your first banner, allow notifications from **IBM Notifier Banner** when macOS asks. A working pop-up does not confirm banner permissions.

## Syntax

- `ibmnotifier://`
- `ibmnotifier://?mode=banner`
- `ibmnotifier://?mode=popup&timer=10`

A banner goes to Notification Center. macOS controls how long it stays on screen. Apprise can finish once IBM Notifier reports that macOS accepted the request, even if you never click the banner. Focus settings can still silence or hide it.

A pop-up opens a window. Apprise waits for you to dismiss it or for the timer to expire. Both outcomes count as success.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                   |
| -------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| mode     | No       | Choose `banner` (default) or `popup`.                                                                                                         |
| timer    | No       | Set 1 to 45 seconds, default 10. This controls pop-up duration or the wait for banner confirmation. Allow extra time for startup and cleanup. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a local banner.

```bash
apprise -t "Build finished" -b "Tests passed." ibmnotifier://
```

Show a pop-up for up to 15 seconds.

```bash
apprise -n warning -t "Backup skipped" -b "Connect the backup drive." 'ibmnotifier://?mode=popup&timer=15'
```

## Troubleshooting

If a banner does not appear, open **System Settings → Notifications → IBM Notifier Banner** and check **Allow Notifications**. Also check your Focus settings.

If a banner appears but Apprise reports failure, check Notification Center before retrying to avoid a duplicate. Apprise uses `pgrep` and the macOS unified log to check the acknowledgement from the helper it launched. Restricted log access or changes to IBM Notifier's log messages can prevent confirmation. Use `mode=popup` if banner confirmation is unavailable.

Avoid including secrets in alerts. The title and body are passed as command arguments and may appear in system logs or on the lock screen.
