---
title: "EchoNotify Notifications"
description: "Send monitoring alerts and task updates to an EchoNotify channel."
sidebar:
  label: "EchoNotify"

source: https://echo.dorimu.cn/
keywords: "Echo酱"

schemas:
  - echonotify

sample_urls:
  - echonotify://{push_id}/
  - echonotify://{push_id}/?secret={secret}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Sign in to the [EchoNotify dashboard](https://echo.dorimu.cn/dashboard/user/) and open **Channel Management** (频道管理).
2. Select a regular notification channel. Check that it lists the device you want to notify.
3. Copy the channel’s **Push ID** (推送 ID).

## Syntax

Create a file named `alerts.conf`. Copy the URL that matches your channel settings into the file.

| Request signing | URL                                       |
| --------------- | ----------------------------------------- |
| Disabled        | `echonotify://{push_id}/`                 |
| Enabled         | `echonotify://{push_id}/?secret={secret}` |

**Keep this file private.** Anyone with the complete URL can send messages to your channel.

## Parameter Breakdown

Replace each placeholder, including the braces, and save the file.

| Placeholder | What to enter                                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `{push_id}` | The Push ID you copied from Channel Management.                                                                                                |
| `{secret}`  | The 64-character [signing key](https://echo.dorimu.cn/guide/signing/) you saved when you enabled signing. EchoNotify shows each key only once. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Send a Test Notification

Open a terminal in the folder where you saved `alerts.conf`. **This command sends a real notification to the devices on your channel.**

```bash
apprise -c alerts.conf -t "EchoNotify test" -b "Apprise sent this message."
```

Look for **EchoNotify test** on your device. If Apprise reports success but you don’t see a notification, open **Message Center** (消息中心) in the dashboard. Select the test message and check the delivery status for your device.

Apprise keeps the first 120 characters of the title and the first 4,000 characters of the message by default.
