---
title: "Mezon Notifications"
description: "Send plain-text notifications to a Mezon channel through an incoming webhook."
sidebar:
  label: "Mezon"

source: https://mezon.ai

schemas:
  - mezon

has_chat: true

body_formats:
  - text

sample_urls:
  - mezon://{channel_id}/{token}
  - https://webhook.mezon.ai/webhooks/{channel_id}/{token}

limits:
  max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[Mezon](https://mezon.ai) channel webhooks deliver plain-text notifications to a channel.

:::note
Only channel webhooks are supported. Clan webhooks (`/clanwebhooks/...`), file attachments, mentions, and custom usernames are not supported.
:::

## Account Setup

You need the **Manage Channel** permission to create a webhook.

1. Right-click the channel and select **Edit Channel**.
2. Open **Integrations**.
3. Select **Create Webhook** (or **View Webhook** if the channel already has one), then **New Webhook**.
4. Open the new webhook and select **Copy Webhook URL**.

The webhook URL looks like this:

```text
https://webhook.mezon.ai/webhooks/1234567890123456789/abcDEF123_-xyz.987UVW_-456
```

This matches `https://webhook.mezon.ai/webhooks/{channel_id}/{token}`. See the [Mezon channel webhook guide](https://mezon.ai/docs/en/developer/webhooks/channel-webhook) for details.

:::caution
Anyone who has your webhook URL can post to the channel. Keep it private.
:::

## Message Format and Length

Mezon has no separate title field, so Apprise puts the title on the first line above the body.

- Mezon formats `http://` and `https://` links and triple-backtick code blocks automatically.
- Other Markdown (such as `**bold**` or `[text](url)`) arrives as typed. HTML input is converted to plain text.
- Apprise truncates messages at 2,000 UTF-8 bytes by default. Add `?overflow=split` to send longer messages as multiple posts.

## Limits

A webhook accepts 5 requests per second. Apprise waits 0.2 seconds between requests to stay within that rate. Sending too fast returns error `429`, and Apprise reports the notification as failed.

If a 2,000-byte message contains almost only links or `<`, `>`, and `&` characters, it can still exceed Mezon's encoded limit. Mezon then refuses it or posts a length notice instead.

## Syntax

Valid syntax is as follows:

- `mezon://{channel_id}/{token}`
- `https://webhook.mezon.ai/webhooks/{channel_id}/{token}`

A trailing slash and query options (such as `?overflow=split`) are supported on both forms.

## Parameter Breakdown

| Variable   | Required | Description                                                                            |
| ---------- | -------- | -------------------------------------------------------------------------------------- |
| channel_id | Yes      | The numeric channel ID from your webhook URL.                                          |
| token      | Yes      | The webhook token from your webhook URL (two base64url parts separated by a dot, `.`). |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a notification using the `mezon://` URL:

```bash
# Replace these example values with your Channel ID and Webhook Token
apprise -vv -t "Backup" -b "The nightly backup finished." \
    "mezon://1234567890123456789/abcDEF123_-xyz.987UVW_-456"
```

Send a notification using the copied webhook URL directly:

```bash
apprise -vv -t "Backup" -b "The nightly backup finished." \
    "https://webhook.mezon.ai/webhooks/1234567890123456789/abcDEF123_-xyz.987UVW_-456"
```

Send a long notification as multiple messages:

```bash
apprise -vv -b "$(cat report.txt)" \
    "mezon://1234567890123456789/abcDEF123_-xyz.987UVW_-456?overflow=split"
```

Use a YAML configuration file:

```yaml
urls:
  - mezon://1234567890123456789/abcDEF123_-xyz.987UVW_-456:
      tag: alerts
```
