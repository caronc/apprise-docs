---
title: "CallMeMCP Notifications"
description: "Send a text to your own phone through the /call-me app for iPhone and Android."
sidebar:
  label: "CallMeMCP"

source: https://callmemcp.com

schemas:
  - callmemcp

body_formats:
  - text

keywords: "call-me"

sample_urls:
  - callmemcp://{number}

limits:
  max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[CallMeMCP](https://callmemcp.com) (the /call-me app for iPhone and Android) sends your notifications to your own phone. A notification arrives as a text message in the app.

:::note
The /call-me app needs a paid subscription, which you start in the app. A /call-me number only reaches the phone it was issued to. CallMeMCP is not related to [CallMeBot](../callmebot/).
:::

## Account Setup

There is no account and no API key.

1. Install the /call-me app from the [App Store](https://apps.apple.com/app/id6789575165) or [Google Play](https://play.google.com/store/apps/details?id=com.serdaroztetik.callmeai).
2. Start a subscription in the app and allow notifications.
3. Open **My Number** and copy the 10 digit number shown there. This is your `{number}`.

:::caution
Anyone who has your number can text and ring your phone. Keep it private, the same way you would keep a token private. You can replace it in the app.
:::

The `{number}` is a /call-me number, not a telephone number. A value starting with `+` or `0` is rejected. Dashes, spaces, dots and brackets are ignored.

## Delivery

A text succeeds when the phone was notified. If notifications are turned off for /call-me on the phone, the text is still saved in the app, but Apprise reports the notification as failed.

## Message Length

A message can be up to 2,000 characters. A longer message is refused. Add `?overflow=truncate` to keep the first 2,000 characters. With `?overflow=split` a long text is sent as several messages.

CallMeMCP limits how often messages can be sent. When the limit is reached, Apprise reports error `429`.

## Syntax

Valid syntax is as follows:

- `callmemcp://{number}`
- `callmemcp://?to={number}`

## Parameter Breakdown

| Variable | Required | Description                                                                                 |
| -------- | -------- | ------------------------------------------------------------------------------------------- |
| number   | Yes      | The 10 digit number shown under **My Number** in the app. It can also be given with `?to=`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a text to your phone:

```bash
# Replace 5550001234 with the number shown under My Number
apprise -vv -t "Backup" -b "The nightly backup finished." \
    callmemcp://5550001234
```

Keep a long notification to one text:

```bash
apprise -vv -b "$(cat report.txt)" \
    "callmemcp://5550001234?overflow=truncate"
```

Use a YAML configuration file:

```yaml
urls:
  - callmemcp://5550001234:
      tag: alerts
```

:::tip
The number `5550001234` is the CallMeMCP demo line. It does not reach a real phone, so you can use it to try the syntax.
:::
