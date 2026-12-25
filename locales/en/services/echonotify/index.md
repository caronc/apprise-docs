---
title: "EchoNotify Notifications"
description: "Send monitoring alerts and task updates to an EchoNotify channel."
sidebar:
  label: "EchoNotify"

source: https://echo.dorimu.cn/
keywords: "Echo酱"

schemas:
  - echonotify

limits:
  max_chars: 4000

sample_urls:
  - echonotify://{push_id}/
  - echonotify://{push_id}/?secret={secret}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Sign in to the [EchoNotify dashboard](https://echo.dorimu.cn/dashboard/user/) and open **Channel Management** (频道管理).
2. Select a regular notification channel. Check that it lists the device you want to notify.
3. Copy the channel's **Push ID** (推送 ID).
4. If you turned on [request signing](https://echo.dorimu.cn/guide/signing/) for the channel, also use the 64-character signing key you saved at the time. EchoNotify shows each key only once.

## Syntax

Valid syntax is as follows:

- `echonotify://{push_id}/`
- `echonotify://{push_id}/?secret={secret}`

Use the second form when the channel has request signing turned on. Keep these URLs private, since anyone with the complete URL can send messages to your channel.

## Parameter Breakdown

| Variable | Required | Description                                                                                       |
| -------- | -------- | ------------------------------------------------------------------------------------------------- |
| push_id  | Yes      | The Push ID you copied from Channel Management. It is case-sensitive.                             |
| secret   | No       | The 64-character signing key for the channel. Only needed when the channel has signing turned on. |

<!-- TEMPLATE:SERVICE-PARAMS -->

A title can be up to 120 characters and a message up to 4,000. A longer one is sent as is by default, and EchoNotify may refuse it. Add `?overflow=truncate` to your URL to cut it to fit. When no title is given, `Apprise` is sent as the title.

## Examples

Send an EchoNotify notification:

```bash
# Assume:
#  - our {push_id} is DemoChannel_AbC-123
apprise -vv -t "EchoNotify test" -b "Apprise sent this message." \
   echonotify://DemoChannel_AbC-123/
```

Send a notification to a channel that has request signing turned on:

```bash
# Assume:
#  - our {push_id} is DemoChannel_AbC-123
#  - our {secret} is 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
apprise -vv -t "EchoNotify test" -b "Apprise sent this message." \
   "echonotify://DemoChannel_AbC-123/?secret=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
```

If Apprise reports success but you don't see a notification, open **Message Center** (消息中心) in the dashboard. Select the test message and check the delivery status for your device.
