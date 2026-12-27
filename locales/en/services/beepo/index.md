---
title: "Beepo Notifications"
description: "Send notifications to a Beepo chat and get a push on iPhone, Android or desktop, with priorities, colors, tap-to-open links, grouping and attachments."
sidebar:
  label: "Beepo"

source: https://beepo.dev

schemas:
  - beepo

body_formats:
  - text

has_attachments: true
has_chat: true

sample_urls:
  - beepo://{key}

limits:
  - name: "Title"
    max_chars: 120
  - name: "Body"
    max_chars: 4096
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[Beepo](https://beepo.dev) shows alerts from scripts, servers and apps as cards in a chat, with a push to your phone or desktop.

1. Sign in at [app.beepo.dev](https://app.beepo.dev) or in the Beepo app for iPhone or Android. There is a free plan.
1. Choose **+**, then **Add a source**, then **A script or server**, and name the chat.
1. Copy the URL that Beepo shows. It looks like `https://in.beepo.dev/h/{label}/{key}`. Treat it like a password.

The last part of that URL is your `{key}`. The `{label}` only makes the URL easier to recognize.

## Syntax

Valid syntax is as follows:

- `beepo://{key}`

You can also paste the URL from Beepo straight into Apprise:

- `https://in.beepo.dev/h/{label}/{key}`

## Parameter Breakdown

| Variable | Required | Description                                                                                      |
| -------- | -------- | ------------------------------------------------------------------------------------------------ |
| key      | Yes      | The last part of the URL Beepo shows for a script chat. It can also be given as `?key=`.         |
| priority | No       | `low` arrives without a sound, `high` breaks through quiet hours. The default is `normal`.       |
| click    | No       | An `https://` link that the card opens.                                                          |
| group    | No       | Cards with the same group fold into one card.                                                    |
| topic    | No       | Also shows the card in the chats that follow this topic. Use a lowercase name such as `servers`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Notification Types

The Apprise notification type decides the color of the card:

| Type      | Card                                                                    |
| --------- | ----------------------------------------------------------------------- |
| `info`    | No color, or red when the priority is `high`                            |
| `success` | Green. It arrives without a sound unless you set the priority to `high` |
| `warning` | Amber                                                                   |
| `failure` | Red                                                                     |

## Attachments

Beepo shows a picture on the card, and any other file as a download.

- The first file is placed on the same card as your message. A message of more than one line is sent as a card of its own, followed by the file.
- Every other file becomes its own card, which arrives without a sound.
- The largest file is 5 MB on the free plan and 25 MB on the paid plans.
- If Beepo refuses a file, Apprise reports the notification as failed. A one-line message sent with that file may not arrive either.

## Examples

Send a Beepo notification:

```bash
# Assuming our {key} is k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Backup Done" -b "nas01, 4 minutes" \
   "beepo://k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa"
```

Send a red card that breaks through quiet hours, with a link to open:

```bash
# Assuming our {key} is k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Backup Failed" -b "Disk full on nas01" -n failure \
   "beepo://k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa?priority=high&click=https://example.com"
```

Send a camera snapshot:

```bash
# Assuming our {key} is k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Motion" -b "Front door" --attach snapshot.jpg \
   "beepo://k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa"
```
