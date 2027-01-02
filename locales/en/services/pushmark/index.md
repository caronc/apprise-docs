---
title: "Pushmark Notifications"
description: "Send push notifications to an iPhone or iPad through a Pushmark channel."
sidebar:
  label: "Pushmark"

source: https://pushmark.app

schemas:
  - pushmark

sample_urls:
  - https://api.pushmark.app/{channel}
  - pushmark://{channel}

limits:
  - name: "Title"
    max_chars: 255
  - name: "Body"
    max_chars: 3000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[Pushmark](https://pushmark.app) sends push notifications to iPhone and iPad (iOS 26 or later). Messages go to a channel, and every phone that follows the channel receives them.

1. Install Pushmark from the [App Store](https://apps.apple.com/app/pushmark/id6727016886) and create a channel. No account is needed.
2. Copy the channel's address. It looks like `https://api.pushmark.app/{channel}`, and the last part is the channel's hash.

You can use the address as it is, or write `pushmark://{channel}`.

:::caution
Whoever has the hash can send to the channel and read it. Treat it like a password.
:::

## Syntax

Valid syntax is as follows:

- `https://api.pushmark.app/{channel}`
- `pushmark://{channel}`

## Parameter Breakdown

| Variable | Required | Description                                                                                     |
| -------- | -------- | ----------------------------------------------------------------------------------------------- |
| channel  | Yes      | The hash of your channel: the last part of its address. Upper and lower case make a difference. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Notification Types

The Apprise notification type sets the icon and the color of the message in the app:

| Apprise   | Pushmark  |
| --------- | --------- |
| `info`    | `info`    |
| `success` | `success` |
| `warning` | `warning` |
| `failure` | `error`   |

## Limits

Pushmark accepts 60 requests per minute. The free plan includes 500 notifications a month.

## Examples

Send a Pushmark notification:

```bash
# Assuming our {channel} is abc123DEF
apprise -vv -t "Backup finished" -b "All 3 volumes copied" \
   pushmark://abc123DEF
```

Send a failure, which the app shows in red:

```bash
# Assuming our {channel} is abc123DEF
apprise -vv -n failure -t "Backup failed" -b "Disk full on nas-1" \
   pushmark://abc123DEF
```
