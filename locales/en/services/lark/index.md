---
title: "Lark (Feishu) Notifications"
description: "Send messages to Lark (Feishu) groups and chats through a custom bot webhook, as plain text or Markdown cards colored by notification type."
sidebar:
  label: "Lark (Feishu)"

source: https://open.larksuite.com/

schemas:
  - lark

has_chat: true

body_formats:
  - text: default
  - markdown

sample_urls:
  - https://open.larksuite.com/open-apis/bot/v2/hook/{token}
  - lark://{token}

limits:
  max_chars: 19985
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Lark (also known as Feishu in China) allows you to create **custom bots** that can send notifications to groups and chats using **incoming webhooks**.

1. Visit the [Lark Developer Console](https://open.larksuite.com/) and create or access your app.
2. Under **Features**, enable **Bot** and turn on the **Custom Bot** feature.
3. From the app's **Bot settings**, generate a **Webhook URL**.
4. Copy the webhook. It will look like this:

   ```text
   https://open.larksuite.com/open-apis/bot/v2/hook/abcdef1234567890abcdef1234567890
   ```

This webhook contains a single unique token at the end. This is all Apprise needs to deliver messages.

While you can use the full webhook URL directly, Apprise also supports a simplified form using the `lark://` schema.

## Syntax

Valid syntax is as follows:

- `https://open.larksuite.com/open-apis/bot/v2/hook/{token}`
- `lark://{token}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                            |
| -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Yes      | The 32-character integration key at the end of your webhook URL.                                                                                                       |
| format   | No       | Accepts `text` (the default) or `markdown`. Markdown is sent as a card that shows the formatting, with the title in the card header coloured by the notification type. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Using the simplified Apprise URL:

```bash
# Assuming our token is abcdef1234567890abcdef1234567890

apprise -vv -t "Lark Title" -b "Body of message" \
   lark://abcdef1234567890abcdef1234567890
```

Using the full native URL as-is:

```bash
apprise -vv -t "Lark Title" -b "Body of message" \
   https://open.larksuite.com/open-apis/bot/v2/hook/abcdef1234567890abcdef1234567890
```

Send a Markdown notification as a card:

```bash
apprise -vv -t "Disk Alert" -b "**/var** is 95% full" \
   "lark://abcdef1234567890abcdef1234567890?format=markdown"
```
