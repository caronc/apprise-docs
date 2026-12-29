---
title: "Adafruit IO Notifications"
description: "Write notification text or severity to Adafruit IO feeds for your dashboards and devices."
sidebar:
  label: "Adafruit IO"

source: https://io.adafruit.com/

schemas:
  - adafruitio

body_formats:
  - text

sample_urls:
  - adafruitio://{username}:{io_key}@{feed_key}
  - adafruitio://{username}:{io_key}@{feed_key1}/{feed_key2}/{feed_keyN}
  - adafruitio://{username}:{io_key}@{feed_key}?mode=severity

limits:
  max_chars: 1024
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Sign in to [Adafruit IO](https://io.adafruit.com/) and create a private feed for your notifications.
2. Copy the **feed key** from the feed's details. When the feed is in a group, place the group key in front of it, such as `lab.alerts`.
3. Click the key icon to find your **Username** and **Active Key**. Treat the key like a password.

:::note
Each notification adds one value to the feed. Check for any automations that react to new data before you test.
:::

## Syntax

Valid syntax is as follows:

- `adafruitio://{username}:{io_key}@{feed_key}`
- `adafruitio://{username}:{io_key}@{feed_key1}/{feed_key2}/{feed_keyN}`
- `adafruitio://{username}:{io_key}@{feed_key}?mode={mode}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                              |
| -------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| username | Yes      | Your Adafruit IO username.                                                                                                                                                                               |
| io_key   | Yes      | Your Adafruit IO Active Key.                                                                                                                                                                             |
| feed_key | Yes      | The key of a feed to write to. List as many as you like. Use `group_key.feed_key` for a feed in a group.                                                                                                 |
| to       | No       | An alias for `feed_key`. Separate more than one with a comma.                                                                                                                                            |
| mode     | No       | `text` writes the title and body, such as `Server: Online`. `severity` writes only the notification type (`info`, `success`, `warning` or `failure`), which suits a status light. The default is `text`. |
| paid     | No       | Set to `yes` when you have a paid (IO+) account, so Apprise waits 1 second between values instead of 2. The default is `no`.                                                                             |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Limits

- A feed accepts 1 KB per value while its history is turned on, and 512 KB when it is turned off. The limit is counted in bytes, so accented letters and emoji use more room.
- A free account can write 30 values a minute, and a paid (IO+) account can write 60. Every feed you list counts as one value.

## Examples

Write a message to a feed:

```bash
# Assuming our {username} is demo
# Assuming our {io_key} is aio_DemoKey123
# Assuming our {feed_key} is home-it
apprise -vv -t "Server" -b "Online" \
   "adafruitio://demo:aio_DemoKey123@home-it"
```

Write only the severity to a feed:

```bash
apprise -vv -n success -b "Online" \
   "adafruitio://demo:aio_DemoKey123@home-it?mode=severity"
```

Write to a feed and to another one inside a group:

```bash
apprise -vv -t "Server" -b "Online" \
   "adafruitio://demo:aio_DemoKey123@home-it/lab.alerts"
```

Write to several feeds with a paid (IO+) account:

```bash
apprise -vv -t "Server" -b "Online" \
   "adafruitio://demo:aio_DemoKey123@home-it/lab.alerts?paid=yes"
```

Write a long message as several values:

```bash
apprise -vv -b "$(cat report.txt)" \
   "adafruitio://demo:aio_DemoKey123@home-it?overflow=split"
```
