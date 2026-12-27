---
title: "Adafruit IO Notifications"
description: "Publish notification text or severity to an existing Adafruit IO feed."
sidebar:
  label: "Adafruit IO"

source: https://io.adafruit.com/

schemas:
  - adafruitio

body_formats:
  - text

sample_urls:
  - adafruitio://{username}:{io_key}@{feed_key}
  - adafruitio://{username}:{io_key}@{feed_key}?mode=severity
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Sign in to [Adafruit IO](https://io.adafruit.com/) and create a private feed for notifications.
2. Copy its **feed key** from the feed details. For a grouped feed, use the full key, such as `lab.alerts`.
3. Obtain your Adafruit IO username and active IO key. Keep the complete Apprise URL in a secret manager.

## Choose a Value

Each notification writes one data point to the feed over HTTPS. A dashboard or a subscribed device can display the latest value. Check for automations that respond to new data before testing.

- **Text** is the default. A notification titled `Server` with body `Online` writes `Server: Online`. Without a title, only the body is stored.
- **Severity** writes the Apprise notification type, such as `success` or `failure`. Use this mode to drive a status indicator without storing message text.

## Examples

Publish a message to the feed:

```text
adafruitio://{username}:{io_key}@home-it
```

Publish only the severity:

```text
adafruitio://{username}:{io_key}@home-it?mode=severity
```

The plugin rejects values over 1,024 UTF-8 bytes, including the title and separator. See the [Adafruit IO HTTP API](https://io.adafruit.com/api/docs/) for account limits and API details.
