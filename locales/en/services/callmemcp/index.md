---
title: "CallMeMCP Notifications"
description: "Text or ring your own phone through the /call-me app for iPhone and Android."
sidebar:
  label: "CallMeMCP"

source: https://callmemcp.com

schemas:
  - callmemcp

body_formats:
  - text

keywords: "call-me, phone call"

sample_urls:
  - callmemcp://{number}
  - callmemcp://{number}?mode=call

limits:
  max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[CallMeMCP](https://callmemcp.com) (the /call-me app for iPhone and Android) sends your notifications to your own phone. A notification arrives as a text message in the app, or the phone rings with a call and the message is read out loud.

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

## Text or Call

By default the notification is sent as a text. Add `?mode=call` to ring the phone instead.

- A **text** succeeds when the phone was notified.
- A **call** succeeds when somebody picks up. A call that is declined or not answered counts as a failed notification.

A call keeps the sending program waiting until the phone is answered or the ringing ends, which can take a few minutes. Apprise hangs up once the message has been delivered, and does not read or log what is said back.

Apprise gives up on a single service after 60 seconds by default and reports a timeout, even if the call is answered later. To leave room for a call, raise that limit, for example with `--service-limit 330` on the command line or `AppriseAsset(service_timeout=330)` in Python.

Use calls for the notifications that cannot wait, and texts for everything else.

## Message Length

A message can be up to 2,000 characters. A longer message is refused. Add `?overflow=truncate` to keep the first 2,000 characters. With `?overflow=split` a long text is sent as several messages; in call mode each part would ring the phone again, so prefer `truncate` for calls.

CallMeMCP limits how often messages can be sent. When the limit is reached, Apprise reports error `429`.

## Syntax

Valid syntax is as follows:

- `callmemcp://{number}`
- `callmemcp://{number}?mode=call`
- `callmemcp://?to={number}`

## Parameter Breakdown

| Variable | Required | Description                                                                                 |
| -------- | -------- | ------------------------------------------------------------------------------------------- |
| number   | Yes      | The 10 digit number shown under **My Number** in the app. It can also be given with `?to=`. |
| mode     | No       | `text` (the default) sends a text message. `call` rings the phone and reads the message.    |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a text to your phone:

```bash
# Replace 5550001234 with the number shown under My Number
apprise -vv -t "Backup" -b "The nightly backup finished." \
    callmemcp://5550001234
```

Ring your phone and have the message read out loud:

```bash
apprise -vv -b "The production site is down." \
    "callmemcp://5550001234?mode=call"
```

Keep a long notification to one call:

```bash
apprise -vv -b "$(cat report.txt)" \
    "callmemcp://5550001234?mode=call&overflow=truncate"
```

Use a YAML configuration file, with a text for routine messages and a call for urgent ones:

```yaml
urls:
  - callmemcp://5550001234:
      tag: routine
  - callmemcp://5550001234?mode=call:
      tag: urgent
```

:::tip
The number `5550001234` is the CallMeMCP demo line. It answers by itself and does not reach a real phone, so you can use it to try the syntax.
:::
