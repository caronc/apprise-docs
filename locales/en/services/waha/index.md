---
title: "WAHA Notifications"
description: "Send WhatsApp notifications from your own number through a self-hosted WAHA (WhatsApp HTTP API) server."
sidebar:
  label: "WAHA"

source: https://waha.devlike.pro

schemas:
  - waha: insecure
  - wahas

has_attachments: true
has_chat: true
has_selfhosted: true

body_formats:
  - markdown

sample_urls:
  - waha://{host}:{port}/{phone_no}
  - waha://{apikey}@{host}:{port}/{phone_no}
  - wahas://{apikey}@{host}/{phone_no1}/{group_id}/{chat_id}

limits:
  max_chars: 4096
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
WAHA (WhatsApp HTTP API) runs on your own server and sends messages from your own WhatsApp number by linking it the same way WhatsApp Web does. It can reach people, groups and WhatsApp Channels, and needs no Meta business verification or message templates.
:::

## Account Setup

1. Start WAHA on your server. With Docker, this is `docker run -it -p 3000:3000 devlikeapro/waha`. See the [WAHA quick start](https://waha.devlike.pro/docs/overview/quick-start/) for more options.
2. Open the WAHA dashboard (for example `http://localhost:3000/dashboard`) and start the `default` session.
3. On your phone, open WhatsApp and go to **Settings** > **Linked Devices** > **Link a Device**, then scan the QR code shown in the dashboard.
4. If you started WAHA with an API key (`WAHA_API_KEY`), keep it handy. This is your `{apikey}`.

To send to a group, you need its ID. WAHA's built-in API page lists your groups and their IDs under **Groups**. A group ID looks like `120363042829563251@g.us`.

## Syntax

Valid syntax is as follows:

- `waha://{host}:{port}/{phone_no}`
- `waha://{apikey}@{host}:{port}/{phone_no}`
- `waha://{apikey}@{host}:{port}/{group_id}`
- `wahas://{apikey}@{host}/{phone_no1}/{group_id}/{chat_id}`

Use `wahas://` when WAHA is reached over `https://`, such as behind a reverse proxy.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                    |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------ |
| host     | Yes      | The hostname or IP address of your WAHA server.                                                                                |
| port     | No       | The port WAHA listens on. WAHA uses `3000` unless you changed it.                                                              |
| apikey   | No       | The API key WAHA was started with (`WAHA_API_KEY`). Leave it out if WAHA has no API key. It can also be given with `?apikey=`. |
| phone_no | No       | A phone number to notify, including the country code.                                                                          |
| group_id | No       | A group to notify. Give the number alone (`120363042829563251`) or the full ID (`120363042829563251@g.us`).                    |
| chat_id  | No       | Any other WhatsApp chat ID, sent as-is. For example a WhatsApp Channel ending in `@newsletter`, or a contact ending in `@lid`. |
| session  | No       | The WAHA session to send from. The default is `default`.                                                                       |
| preview  | No       | Set to `no` to stop WhatsApp from showing a preview of the first link in the message. The default is `yes`.                    |

At least one phone number, group or chat must be given. Add as many as you like, separated by a slash.

Attachments are sent after the message. JPEG pictures are sent as photos and MP4 files as videos. Every other file is sent as a document.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a WhatsApp message to one phone number:

```bash
# Replace 15551234567 with the phone number to notify
apprise -vv -t "Alert" -b "Backup complete." \
    waha://localhost:3000/15551234567
```

Send a WhatsApp message to a phone number and a group, with an attachment, using an API key:

```bash
# Replace abcd1234 with your WAHA API key
apprise -vv -b "Here is today's report." \
    --attach=/path/to/report.pdf \
    waha://abcd1234@localhost:3000/15551234567/120363042829563251
```

Send from a second session, without a link preview, over `https://`:

```bash
apprise -vv -b "Status page: https://example.com/status" \
    "wahas://abcd1234@waha.example.com/15551234567?session=work&preview=no"
```
