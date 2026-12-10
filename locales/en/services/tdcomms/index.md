---
title: "Todoist Comms Notifications"
description: "Start a new thread in a Todoist Comms channel, or add a comment to an existing thread."
sidebar:
  label: "Todoist Comms"

source: https://comms.todoist.com

schemas:
  - tdcomms

has_attachments: true
has_chat: true

body_formats:
  - markdown: default

sample_urls:
  - tdcomms://{token}/#{channel_id}
  - tdcomms://{token}/+{thread_id}
  - tdcomms://{token}/#{channel_id}/+{thread_id}
  - tdcomms://?token={token}&to={channel_id}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

Todoist Comms is the team chat from Todoist that replaces [Twist](/services/twist/).

## Account Setup

1. Sign in to [Todoist](https://app.todoist.com) as the account that should post the messages. A separate Todoist account for your bot keeps its messages apart from your own.
2. Open **Settings > Integrations > Developer** and copy the API token. This is your `{token}`.
3. Open the channel or thread in [Todoist Comms](https://comms.todoist.com). Its ID is part of the web address:

   ```text
   https://comms.todoist.com/{team_id}/ch/{channel_id}/t/{thread_id}
   ```

Todoist explains how to move a Twist bot over in [Move your Twist bots to Todoist Comms](https://www.todoist.com/help/comms/integrations/move-your-twist-bots-to-todoist-comms-2KXEvktYi).

## How a Notification Is Posted

- A channel target starts a new thread for each notification. The title becomes the thread title. A message without a title gets the thread title `Apprise Notifications`.
- A thread target adds a comment to that thread. A comment has no title of its own, so the title is shown as a heading at the top of the comment.
- Attachments are uploaded to the workspace the channel or thread belongs to, then added to the message.
- Each message carries its own ID. If Apprise retries a message, it sends the same ID again, so Todoist Comms never posts it twice.

## Syntax

Valid syntax is as follows:

- `tdcomms://{token}/#{channel_id}`
- `tdcomms://{token}/+{thread_id}`
- `tdcomms://{token}/#{channel_id1}/#{channel_id2}/+{thread_id}`
- `tdcomms://{channel_id}?token={token}`
- `tdcomms://?token={token}&to={channel_id}`

## Parameter Breakdown

| Variable   | Required | Description                                                                                                                                 |
| ---------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| token      | Yes      | The API token of the Todoist account that posts the messages. It can also be given with `?token=`.                                          |
| channel_id | No       | A channel to start a new thread in. Write it with a `#` in front, or with no prefix at all. Separate several targets with a `/`.            |
| thread_id  | No       | A thread to add a comment to. Write it with a `+` in front.                                                                                 |
| to         | No       | More channels and threads, separated by a comma. This is the same as adding them to the path. Write a `#` as `%23` and a `+` as `%2B` here. |

At least one channel or thread is needed. A target that is not a valid ID is dropped with a warning.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Start a new thread in a channel:

```bash
# Replace abc123 with your Todoist API token
# Replace 7YpL3oZ4kZ9vP7Q1tR2sX4 with your channel ID
apprise -vv -t "Backup failed" -b "The nightly backup did not finish." \
    "tdcomms://abc123/7YpL3oZ4kZ9vP7Q1tR2sX4"
```

Add a comment to an existing thread, and attach a file:

```bash
# Replace 9AbN5qB6nB2xR9S3vT4uZ6 with your thread ID
apprise -vv -b "Here is the latest report." --attach=report.pdf \
    "tdcomms://abc123/+9AbN5qB6nB2xR9S3vT4uZ6"
```

Use a YAML configuration file:

```yaml
urls:
  - tdcomms://:
      token: abc123
      to: 7YpL3oZ4kZ9vP7Q1tR2sX4
```
