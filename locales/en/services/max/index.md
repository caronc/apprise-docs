---
title: "MAX Notifications"
description: "Send messages and files to MAX users, group chats and channels through a MAX bot."
sidebar:
  label: "MAX"

source: https://max.ru/

schemas:
  - max

has_attachments: true
has_chat: true

body_formats:
  - text: default
  - markdown
  - html

sample_urls:
  - max://{token}/{chat_id}
  - max://{token}/@{user_id}
  - max://{token}/{chat_id1}/{chat_id2}/@{user_id}

limits:
  max_chars: 4000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

MAX is a Russian messenger. Apprise sends notifications through a MAX bot, which can post to its users, group chats and channels.

## Account Setup

1. Sign up on the [MAX partner platform](https://business.max.ru/self). MAX only lets verified organizations, sole traders and self-employed people create bots, so your profile has to be verified first.
2. Create a bot and wait for it to pass moderation.
3. Copy the bot's token from its settings (**Chat bots**, then the bot's menu, then **Settings**). This is your `{token}`.
4. Start a dialog with the bot, or add it to a group chat or channel. A bot posting to a channel must be one of its admins.

To find a `{chat_id}` or `{user_id}`, send a message to the bot (or in the group chat it was added to), then ask MAX for the bot's latest updates:

```bash
# Replace {token} with your bot token
curl -H "Authorization: {token}" "https://platform-api.max.ru/updates?timeout=0"
```

Look for `chat_id` under `recipient`, and for `user_id` under `sender`. Group chat and channel IDs are negative numbers. This only works while the bot has no webhook set up.

### Which API Host to Use

MAX serves its Bot API from two hosts, picked with `?v=`:

- `v=1` (the default) uses `platform-api.max.ru`, which has a certificate that is trusted everywhere, so it works without any extra setup. MAX has marked this host as deprecated and asks bots to move to `platform-api2.max.ru`, but has not said when it will be turned off.
- `v=2` uses `platform-api2.max.ru`. Its certificate is issued by the Russian Trusted Root CA, which Apprise does not trust out of the box. Notifications fail with a certificate error until that CA is trusted.

To use `?v=2`, trust the Russian Trusted Root CA first:

- If Apprise came from your system's packages (such as `dnf` or `apt`), add the CA to the system's trusted certificates.
- If Apprise was installed with `pip`, it uses its own list of certificates instead. Set the `REQUESTS_CA_BUNDLE` environment variable to a copy of your certificate bundle with the Russian CA added to it.

Adding `?verify=no` also gets past the certificate error, but it turns off certificate checks for the connection, so use it at your own risk.

## Syntax

Valid syntax is as follows:

- `max://{token}/{chat_id}`
- `max://{token}/@{user_id}`
- `max://{token}/{chat_id1}/{chat_id2}/@{user_id}`
- `max://{token}/{chat_id}?v=2`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                          |
| -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Yes      | Your bot's token.                                                                                                                                    |
| chat_id  | No       | A dialog, group chat or channel to notify. Group chats and channels have negative IDs.                                                               |
| user_id  | No       | A user to notify, written after an `@` (for example `@123456789`). The user must have started a dialog with the bot.                                 |
| v        | No       | The API host to use: `1` (the default) for `platform-api.max.ru`, or `2` for `platform-api2.max.ru`. See [above](#which-api-host-to-use).            |
| silent   | No       | Set to `yes` to deliver without a notification sound. The default is `no`. Leave it off for channels, since MAX always notifies channel subscribers. |
| preview  | No       | Set to `no` to stop MAX from showing a preview of the first link in the message. The default is `yes`.                                               |

At least one chat or user must be given. Add as many as you like, separated by a slash.

Attachments are sent after the message, one per message. Pictures, videos and MP3 or M4A audio are shown in the chat, and every other file is sent as a document.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a message to a group chat:

```bash
# Replace {token} with your bot token
# and -70801090403050 with your group chat ID
apprise -vv -t "Alert" -b "The main server is not responding." \
    "max://{token}/-70801090403050"
```

Send a message with an attachment to a group chat and a user, through the newer API host:

```bash
apprise -vv -b "Here is today's report." \
    --attach=/path/to/report.pdf \
    "max://{token}/-70801090403050/@123456789?v=2"
```
