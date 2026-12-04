---
title: "VK (Vkontakte) Notifications"
description: "Send messages and files from a VK community to people and group chats."
sidebar:
  label: "VK"

source: https://vk.com/

schemas:
  - vk

has_attachments: true
has_chat: true

body_formats:
  - text

keywords: "vkontakte"

sample_urls:
  - vk://{token}/{peer_id}
  - vk://{token}/{peer_id1}/{peer_id2}

limits:
  max_chars: 9000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

VK (VKontakte) is a Russian social network. Apprise sends notifications as messages from a VK community, to people who wrote to the community and to group chats the community was added to.

## Account Setup

You need to be an admin of a VK community.

1. Open your community and go to **Manage**, then **Messages**, and turn **Community messages** on.
2. To post into group chats, open **Bot settings** on the same page and allow the community to be added to chats. Then add the community to the chat.
3. Go to **Manage**, then **API usage**, then **Access tokens**, and create a token. Give it access to community messages, photos and documents. This is your `{token}`.

A community can only message a person after that person has written to it first.

To find a `{peer_id}`, send a message to the community (or in the group chat it was added to), then ask VK for the community's conversations:

```bash
# Replace {token} with your community token
curl -H "Authorization: Bearer {token}" \
    "https://api.vk.ru/method/messages.getConversations?v=5.199"
```

Look for `id` under `peer`. A person's peer ID is their user ID. A group chat's peer ID is 2000000000 plus the chat number, so the first chat the community joined is `2000000001`. A community's peer ID is its ID with a minus sign in front, such as `-123456`.

## Syntax

Valid syntax is as follows:

- `vk://{token}/{peer_id}`
- `vk://{token}/{peer_id1}/{peer_id2}`

## Parameter Breakdown

| Variable | Required | Description                                                                                           |
| -------- | -------- | ----------------------------------------------------------------------------------------------------- |
| token    | Yes      | Your community's access token.                                                                        |
| peer_id  | Yes      | A person or group chat to notify. Add as many as you like, separated by a slash.                      |
| preview  | No       | Set to `no` to stop VK from showing a preview of the first link in the message. The default is `yes`. |

Attachments are sent with the message, up to 10 per message. More files follow in further messages. JPEG, PNG, WebP and HEIC pictures are shown in the chat, and every other file is sent as a document. GIFs are sent as documents too, so VK keeps them animated.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a message to a person:

```bash
# Replace {token} with your community token
# and 123456789 with the person's user ID
apprise -vv -t "Alert" -b "The main server is not responding." \
    "vk://{token}/123456789"
```

Send a message with an attachment to a person and a group chat:

```bash
apprise -vv -b "Here is today's report." \
    --attach=/path/to/report.pdf \
    "vk://{token}/123456789/2000000001"
```
