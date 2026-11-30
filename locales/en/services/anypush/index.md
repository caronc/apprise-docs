---
title: "anypush Notifications"
description: "Send push notifications to an Android phone through an anypush channel."
sidebar:
  label: "anypush"

source: https://anypush.app

schemas:
  - anypush

body_formats:
  - text

sample_urls:
  - anypush://{token}
  - anypush://{token}?priority=high&url=https://example.com
  - https://api.anypush.app/h/{token}

limits:
  - name: "Title"
    max_chars: 256
  - name: "Body"
    max_chars: 4096
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[anypush](https://anypush.app) is an Android app that receives push notifications on channels. Each channel has its own address, and anything that can send a web request to that address can push to your phone.

1. Install the anypush app from Google Play.
2. Make a channel in the app and copy its address. It looks like `https://api.anypush.app/h/YOUR_CHANNEL_TOKEN`.
3. Use the token at the end of the address in your Apprise URL, or use the whole address as it is.

:::caution
The channel address is a secret. Anyone who has it can push to your phone.
:::

## Syntax

Valid syntax is as follows:

- `anypush://{token}`
- `anypush://{token}?priority={priority}&url={url}`
- `https://api.anypush.app/h/{token}`

Each Apprise URL sends to one channel. To reach more than one channel, add one URL for each.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                         |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Yes      | The token at the end of your channel address.                                                                                                                       |
| priority | No       | `low`, `normal` or `high`. The default is `normal`. `min` is treated as `low`, `default` and `moderate` as `normal`, and `max`, `urgent` and `emergency` as `high`. |
| url      | No       | A web address (`http` or `https`) that opens when the notification is tapped.                                                                                       |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a simple notification:

```bash
apprise -vv -t "nightly-backup" -b "Backup failed on nas" \
   anypush://YOUR_CHANNEL_TOKEN
```

Send a high priority notification that opens a log when tapped:

```bash
apprise -vv -t "nightly-backup" -b "Backup failed on nas" \
   "anypush://YOUR_CHANNEL_TOKEN?priority=high&url=https://example.com/logs/42"
```

The channel address copied from the app works as an Apprise URL too:

```bash
apprise -vv -b "Backup failed on nas" \
   https://api.anypush.app/h/YOUR_CHANNEL_TOKEN
```
