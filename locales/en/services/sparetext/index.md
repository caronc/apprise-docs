---
title: "Sparetext Notifications"
description: "Send text messages from your own Android phone or iPhone, and your own number, with Sparetext."
sidebar:
  label: "Sparetext"

source: https://sparetext.dev

schemas:
  - sparetext: insecure
  - sparetexts

has_sms: true
has_attachments: true

body_formats:
  - text

sample_urls:
  - sparetext://{apikey}/{phone_no}
  - sparetext://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}
  - sparetext://{apikey}/{phone_no}?device={device_id}
  - sparetexts://{host}/{apikey}/{phone_no}
  - sparetexts://{user}:{password}@{host}:{port}/{apikey}/{phone_no}

limits:
  max_chars: 1600
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

Sparetext sends your notifications as text messages from your own phone, using your own number. The people you notify see a number they already know, and they can reply to it.

Apprise passes the text to your Sparetext account, and the Sparetext app on your phone sends it from the phone's own SIM. A notification title is added to the start of the text, because a text message has no title of its own. Up to 100 phone numbers are handed to Sparetext in one request.

## Account Setup

1. Sign up at [sparetext.dev](https://sparetext.dev).
2. Install the Sparetext app on your phone from the [download page](https://sparetext.dev/download) and pair it with your account. The dashboard walks you through it.
3. Open **API keys** in the dashboard and choose **New API key**. The key starts with `spt_live_`. This is your `{apikey}`.

On Android, the app sends each text by itself. On an iPhone, sending is semi-automatic (through a Shortcut, or one tap per text), and fully automatic when a Mac running Sparetext for Mac sends the texts for it.

If you pair more than one phone, you can choose which one sends with `?device=`. The Device ID is the `id` of each phone in the list that Sparetext returns:

```bash
curl -H "x-api-key: {apikey}" https://sparetext.dev/api/v1/devices
```

If your phone is offline, the text waits and goes out once the phone is back online. By default a text waits up to a day; you can change this for each phone in the dashboard.

:::note
Each text goes out through your phone's own carrier plan, so your carrier's rules apply. Carriers filter bulk texts from personal numbers. Keep to texts people expect, such as alerts to yourself or your team.
:::

:::note
A person who replies STOP is put on your opt-out list, and Sparetext does not text them again until they reply START. Apprise logs a warning for each number that was left out, and the others still get the text.
:::

## Pictures

JPEG, PNG and GIF attachments are sent as pictures (MMS), up to 5 MB each. Every picture is sent, however many you attach. Sparetext fits 3 pictures in one text, so Apprise sends them in groups of 3. For example, 7 pictures go out as 3 texts holding 3, 3 and 1 pictures. Only the first text carries the message. Other kinds of files are left out, and Apprise logs a warning for each one.

## Message Length

A text can be up to 1,600 characters. Sparetext refuses a longer notification, unless you add `?overflow=truncate` (to keep the first 1,600 characters) or `?overflow=split` (to send it as several texts).

Your phone sends a long text as several SMS parts, which arrive joined together. A text written in the basic SMS alphabet (GSM-7) fits 160 characters in one part. A single character outside it, such as an emoji (🔴 or ✅) or a curly quote, sends the whole text as UCS-2, which fits only 70 characters in one part. Your carrier may count each part as one SMS.

In the Sparetext dashboard settings, **Swap look-alike characters** turns curly quotes, long dashes and ellipses into plain ones when that keeps a text in GSM-7. Emoji stay as written.

## Private Server

By default, Apprise sends through Sparetext at sparetext.dev over a secure (https) connection, whether you write `sparetext://` or `sparetexts://`.

To send through another Sparetext server instead, such as a local test server, put the server's host name (and port, when needed) first, followed by your API Key:

- `sparetext://` connects to that server without encryption (http). Your API Key, the phone numbers and the message all travel in plain text, so only use it on a network you trust.
- `sparetexts://` connects to it securely (https).
- If the server sits behind a proxy that asks for a user name and password, put them in front of the host (`user:password@host`).

Apprise works out which server you mean from the URL:

- Your API Key, or `sparetext.dev`, as the host means sparetext.dev.
- A host name with a dot in it (such as `sms.example.com`), an IP address, a port, or a user name and password means your own server.
- A host name such as `localhost` means your own server when the API Key after it starts with `spt_`.

If Apprise guesses wrong, add `?mode=cloud` or `?mode=private` to say which one you mean.

:::note
`?mode=private` only picks the server Apprise talks to. It is not the same as Sparetext's own **Private mode**, which encrypts your texts and is turned on in the Sparetext dashboard settings.
:::

## Syntax

Valid syntax is as follows:

### Cloud Mode

- `sparetext://{apikey}/{phone_no}`
- `sparetext://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `sparetext://{apikey}/{phone_no}?device={device_id}`
- `sparetext://?key={apikey}&to={phone_no1},{phone_no2}`

### Private Mode

- `sparetext://{host}/{apikey}/{phone_no}`
- `sparetext://{host}:{port}/{apikey}/{phone_no}`
- `sparetexts://{host}/{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `sparetexts://{user}:{password}@{host}:{port}/{apikey}/{phone_no}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                                                                                                                    |
| -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Yes      | Your Sparetext API Key. It can also be given with `?key=`.                                                                                                                                                                                                                                     |
| phone_no | Yes      | The phone number to text, including its country code (for example `+12025550123`). Add as many as you like, separated by a slash. You can also use `?to=` with commas between the numbers. A number written without `+` or `00` in front is read in the country set on your Sparetext account. |
| device   | No       | The Device ID of the phone that sends the text. When it is not set, Sparetext uses the phone that last texted that person, or else your default phone.                                                                                                                                         |
| batch    | No       | `yes` (the default) hands up to 100 phone numbers to Sparetext in one request. `no` sends one request per phone number, so a number Sparetext refuses does not hold back the others.                                                                                                           |
| mode     | No       | `cloud` sends through sparetext.dev. `private` sends through the server named by `host`. Apprise works this out from the URL, so you only need it when that guess is wrong.                                                                                                                    |
| host     | No       | The host name or IP address of your own Sparetext server. Leave it out to send through sparetext.dev.                                                                                                                                                                                          |
| port     | No       | The port your Sparetext server listens on. The default is 80 for `sparetext://` and 443 for `sparetexts://`.                                                                                                                                                                                   |
| user     | No       | The user name your server's proxy asks for, if any. Only used with your own server.                                                                                                                                                                                                            |
| password | No       | The password your server's proxy asks for, if any. Only used with your own server.                                                                                                                                                                                                             |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a text to one phone number:

```bash
# Replace spt_live_abc123 with your API Key
# Replace +12025550123 with the phone number to text
apprise -vv -t "Backup" -b "The nightly backup finished." \
    sparetext://spt_live_abc123/+12025550123
```

Send the same notification to two phone numbers:

```bash
apprise -vv -b "The website is down." \
    sparetext://spt_live_abc123/+12025550123/+12025550124
```

Choose which of your phones sends the text:

```bash
apprise -vv -b "Disk space is low." \
    "sparetext://spt_live_abc123/+12025550123?device=dev_abcdefghjkmn"
```

Keep a long notification, such as the changes on a watched web page, to one text:

```bash
apprise -vv -b "$(cat changes.txt)" \
    "sparetext://spt_live_abc123/+12025550123?overflow=truncate"
```

Send a picture with the notification:

```bash
apprise -vv -b "Someone is at the front door." \
    --attach=/path/to/snapshot.jpg \
    sparetext://spt_live_abc123/+12025550123
```

Send through a Sparetext server behind your own proxy, which asks for a user name and password:

```bash
apprise -vv -b "Testing my alerts." \
    "sparetexts://user:password@sms.example.com/spt_live_abc123/+12025550123"
```
