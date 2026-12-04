---
title: "Opush Notifications"
description: "Send push notifications to your phone or to a whole team channel with Opush."
sidebar:
  label: "Opush"

source: https://opu.sh

schemas:
  - opush

has_image: true

body_formats:
  - text: default
  - markdown

sample_urls:
  - opush://{push_key}
  - opush://{push_key1}/{push_key2}/#{channel_key}
  - opush://{push_key}?level=timeSensitive&group=backups
  - https://opu.sh/{push_key}
  - https://opu.sh/c/{channel_key}

limits:
  - name: "Title"
    max_chars: 250
  - name: "Body"
    max_chars: 3500
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[Opush](https://opu.sh) sends push notifications to its phone, watch and desktop apps. It can also pass them on to Slack, Discord and Telegram.

1. Install the Opush app, or sign in at [app.opu.sh](https://app.opu.sh).
2. Copy your push URL. It looks like `https://opu.sh/{push_key}`. The last part is your **Push Key** (22 letters and digits).
3. To reach a whole team, create a team channel. Its URL looks like `https://opu.sh/c/{channel_key}`. Use its **Channel Key** with a `#` in front of it.

:::caution
Your Push Key and Channel Key are secrets. Anyone who has one can send notifications to it.
:::

## Syntax

Valid syntax is as follows:

- `opush://{push_key}`
- `opush://{push_key1}/{push_key2}/{push_keyN}`
- `opush://#{channel_key}`
- `opush://{push_key}/#{channel_key}`
- `https://opu.sh/{push_key}`
- `https://opu.sh/c/{channel_key}`

Write the `#` in front of a Channel Key as `%23` when the URL is typed on the command line or in a browser.

## Parameter Breakdown

| Variable    | Required | Description                                                                                                                                 |
| ----------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| push_key    | Yes\*    | The Push Key of a device. Several can be given.                                                                                             |
| channel_key | Yes\*    | The key of a team channel, with a `#` in front of it (`%23` in a URL). Several can be given.                                                |
| level       | No       | How strongly the notification gets attention: `active`, `timeSensitive`, `passive` or `critical`. Opush uses `active` when this is not set. |
| group       | No       | Notifications with the same group name are shown together on the device.                                                                    |
| sound       | No       | The name of the sound to play, such as `chime` or `alarm`.                                                                                  |
| click       | No       | A web address to open when the notification is tapped.                                                                                      |
| image       | No       | Sends an icon that matches the notification type. Set this to `no` to turn it off. The default is `yes`.                                    |

\* At least one Push Key or Channel Key is required.

Opush shows Markdown in its app and a plain text version on the lock screen.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a simple notification:

```bash
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   opush://AbCdEfGhIjKlMnOpQrStUv
```

Send a time sensitive notification to two devices and a team channel:

```bash
apprise -vv -t "Backup Failed" -b "The nightly backup did not finish" \
   "opush://AbCdEfGhIjKlMnOpQrStUv/ZyXwVuTsRqPoNmLkJiHgFe/%23CcCcCcCcCcCcCcCcCcCc42?level=timeSensitive&group=backups"
```

The push URL copied from Opush works as an Apprise URL too:

```bash
apprise -vv -b "The nightly backup did not finish" \
   https://opu.sh/AbCdEfGhIjKlMnOpQrStUv
```
