---
title: "Stoat (Formerly Revolt) Notifications"
description: "Send messages to Stoat (formerly Revolt) channels with a bot token, on the official service or your own self-hosted server, with embed links and icons."
sidebar:
  label: "Stoat (Formerly Revolt)"

source: https://stoat.chat

schemas:
  - stoat: insecure
  - stoats
  - revolt: insecure
  - revolts

has_chat: true
has_image: true
has_selfhosted: true

sample_urls:
  - stoat://{bot_token}/{channel_id}
  - stoat://{bot_token}/{channel_id1}/{channel_id2}/{channel_id3}
  - stoats://{host}/{bot_token}/{channel_id}
  - stoat://{host}:{port}/{bot_token}/{channel_id}

limits:
  max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
Revolt was renamed to Stoat in 2025. Nothing changes for you: your bot token and channels keep working, and existing `revolt://` and `revolts://` URLs work exactly like `stoat://` and `stoats://`.
:::

## Account Setup

Set up your account on [Stoat](https://stoat.chat/) and generate a bot token

## Syntax

Valid syntax is as follows:

- `stoat://{bot_token}/{channel_id}`
- `stoat://{bot_token}/{channel_id1}/{channel_id2}/{channel_id3}`

### Self-Hosted Server

If you run your own Stoat (or Revolt) server, place its hostname in front of the bot token. Use `stoats://` for a secure (https) server and `stoat://` for a plain (http) one:

- `stoats://{host}/{bot_token}/{channel_id}`
- `stoats://{host}:{port}/{bot_token}/{channel_id1}/{channel_id2}`
- `stoat://{host}/{bot_token}/{channel_id}`
- `stoat://{host}:{port}/{bot_token}/{channel_id}`

The official self-hosted setup serves its API at `/api` (for example `https://stoat.example.com/api`), and Apprise uses this path by default. If your API lives somewhere else, set it with `path=`. Use `path=/` when the API is served from the host root, such as `https://api.example.com/`.

:::note
Apprise picks the self-hosted server on its own when a hostname is followed by the bot token and at least one channel. Add `mode=private` when the channels are only given through `to=`, and `mode=cloud` to force the official Stoat servers. A hostname such as `api.stoat.chat` or `api.revolt.chat` always uses the official servers.
:::

## Parameter Breakdown

| Variable   | Required | Description                                                                                                      |
| ---------- | -------- | ---------------------------------------------------------------------------------------------------------------- |
| bot_token  | Yes      | The token that identifies the bot you created through the Stoat Admin Area.                                      |
| channel_id | Yes      | Identify the users you want your bot to deliver your notifications to. You must specify at least 1 _channel_id_. |
| url        | No       | Optionally specify an Embed URL with the API                                                                     |
| icon_url   | No       | Optionally specify a URL to and Image to over-ride defaults                                                      |
| host       | No       | The hostname of your self-hosted Stoat server                                                                    |
| port       | No       | The port of your self-hosted Stoat server                                                                        |
| path       | No       | The API path of your self-hosted Stoat server. The default is `/api`; use `/` for the host root                  |
| mode       | No       | One of `cloud` (the official Stoat servers) or `private` (your own server). Apprise detects this for you         |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a Stoat notification to lead2gold:

```bash
# Assuming our {bot_token} is Xb3kP9qLm2Vn8RtY4wZc6HjD1sFgA0eU7oIiK5uMpQrNlWvB_yT-xCzE9aSd3fGh
# Assuming the {channel_id} belonging to lead2gold is 01HQX4B3Y6ZK8N1QW3E5R7T9VA
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   stoat://Xb3kP9qLm2Vn8RtY4wZc6HjD1sFgA0eU7oIiK5uMpQrNlWvB_yT-xCzE9aSd3fGh/01HQX4B3Y6ZK8N1QW3E5R7T9VA/
```

Send a Stoat notification through your own self-hosted server:

```bash
# Assuming our server is stoat.example.com (API at /api)
# Assuming our {bot_token} is Xb3kP9qLm2Vn8RtY4wZc6HjD1sFgA0eU7oIiK5uMpQrNlWvB_yT-xCzE9aSd3fGh
# Assuming our {channel_id} is 01HQX4B3Y6ZK8N1QW3E5R7T9VA
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   stoats://stoat.example.com/Xb3kP9qLm2Vn8RtY4wZc6HjD1sFgA0eU7oIiK5uMpQrNlWvB_yT-xCzE9aSd3fGh/01HQX4B3Y6ZK8N1QW3E5R7T9VA
```
