---
title: "WirePusher Notifications"
description: "Send push notifications to Android phones running WirePusher, with custom types, tap actions, images, end-to-end encryption and emergency alerts."
sidebar:
  label: "WirePusher"

source: https://wirepusher.com/

schemas:
  - wirepusher

sample_urls:
  - wirepusher://{id}
  - wirepusher://{id1}/{id2}/{idN}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Install the [WirePusher](https://play.google.com/store/apps/details?id=com.mrivan.wirepusher) app on your Android phone and open it. Your WirePusher ID is shown on its Home screen. No account or token is needed.

In the app you can create notification **types**, each with its own sound, vibration and LED settings, and optionally an encryption password. Send to a type with `type=`.

A WirePusher subscription adds a higher daily limit and **emergency** notifications: the alarm keeps sounding, even with the phone on silent, until you tap Acknowledge.

## Syntax

Valid syntax is as follows:

- `wirepusher://{id}`
- `wirepusher://{id1}/{id2}/{idN}`

## Parameter Breakdown

| Variable  | Required | Description                                                                                                                                       |
| --------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| id        | Yes      | The WirePusher ID shown in the app. Several IDs may be given, and they are sent 5 per request.                                                    |
| type      | No       | A notification type set up in the app.                                                                                                            |
| priority  | No       | `normal` (the default) or `emergency`. An emergency repeats until it is acknowledged. Without a subscription it arrives as a normal notification. |
| callback  | No       | For emergencies: a URL WirePusher calls when the alert is acknowledged.                                                                           |
| action    | No       | A URL opened when the notification is tapped. `click` is accepted as another name for it.                                                         |
| image_url | No       | The URL of an image to show in the notification.                                                                                                  |
| password  | No       | Encrypts the title and message end to end. Set the same password on that type in the app. Requires the `cryptography` package.                    |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a WirePusher notification:

```bash
# Assuming our WirePusher {id} is abc12
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   "wirepusher://abc12"
```

Send an emergency to the `Alerts` type, and be told when it is acknowledged:

```bash
apprise -vv -t "Server down" -b "web01 is not responding" \
   "wirepusher://abc12?type=Alerts&priority=emergency&callback=https://example.com/ack"
```

Send an encrypted notification to two phones:

```bash
apprise -vv -t "Door" -b "Front door opened" \
   "wirepusher://abc12/def34?type=Security&password=mysecret"
```
