---
title: "textbee Notifications"
description: "Send SMS from your own Android phone and number through textbee, to one or many recipients, with SIM choice, delayed sending and long-message splitting."
sidebar:
  label: "textbee"

source: https://textbee.dev

schemas:
  - textbee

has_sms: true

body_formats:
  - text

sample_urls:
  - textbee://{apikey}/{phone_no}
  - textbee://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}
  - textbee://{apikey}/{phone_no}?device={device_id}&sim=2
  - textbee://{apikey}/{phone_no}?delay=30m

limits:
  max_chars: 1500
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[textbee](https://textbee.dev) sends your notifications as SMS from your own Android device, using your own number. The people you notify see a number they already know, and they can reply to it.

Apprise passes the message to your textbee account at `api.textbee.dev`, and the textbee app on your device sends it from the device's own SIM. A notification title is added to the start of the message, because an SMS has no title of its own. Up to 50 phone numbers are handed to textbee in one request.

## Account Setup

1. Sign up at [textbee.dev](https://textbee.dev).
2. Install the textbee app on your Android device from the [download page](https://textbee.dev/download) and connect it to your account. The dashboard walks you through it.
3. Create an API key in the dashboard. This is your `{apikey}`.

The [textbee documentation](https://textbee.dev/docs) covers device setup, dual-SIM devices and scheduled messages in more detail.

You can write a phone number with `+` and its country code, for example `+15555550123`. A number written without one is sent as written, and your device reads it in the country of its SIM. Short codes (such as `900`) work too.

:::note
Each message goes out through your device's own carrier plan, so your carrier's rules apply. Carriers filter bulk messages from personal numbers. Keep to messages people expect, such as alerts to yourself or your team.
:::

## Device and SIM

textbee sends from your default device. If you connect more than one device, choose the one that sends with `?device=`. Copy its Device ID from the device list in the textbee dashboard.

On a dual SIM device, `?sim=2` sends from the second SIM and `?sim=1` from the first one. Without it, the device uses its default SIM. See the [textbee documentation](https://textbee.dev/docs) if your device does not switch SIMs.

## Sending Later

`?delay=` asks textbee to send the message later. It takes one of two forms:

- A duration, counted from the moment of each notification: `30m`, `2h`, `1d`, `1h30m` or `45s`. A saved URL keeps working, because every notification gets its own time.
- A fixed time in ISO 8601, such as `2026-12-24T09:00:00Z` or `2026-12-24T09:00:00+01:00`. A time written without an offset is read in the time zone set with `?tz=`. Without `?tz=`, it is read in your system's time zone, with its summer time rules.

`?schedule=` is another name for `?delay=`.

:::note
A fixed time works only until it passes. After that, Apprise logs a warning and sends nothing, so it never sends a late message at the wrong time. Use a duration in a URL that you save and use again.
:::

## Batches and Retries

Up to 50 phone numbers go to textbee in one request. Add `?batch=no` to send one request per phone number instead. Use it when your plan allows fewer than 50 recipients in one request, or when you want each number to have a batch of its own.

When you add `?retry=`, Apprise sends a request again if it failed. Each request carries an `Idempotency-Key` that stays the same on every attempt. textbee uses the key to avoid sending a batch twice when a retry follows a lost response.

## Message Length

A message can be up to 1,500 characters. A longer notification goes to textbee as it is, and textbee refuses it if it is too large. Add `?overflow=truncate` to keep the first 1,500 characters, or `?overflow=split` to send it as several messages.

Your device sends a long message as several SMS parts, which arrive joined together. A message written in the basic SMS alphabet (GSM-7) fits 160 characters in one part. A single character outside it, such as an emoji, sends the whole message as UCS-2, which fits only 70 characters in one part. Your carrier may count each part as one SMS.

## Syntax

Valid syntax is as follows:

- `textbee://{apikey}/{phone_no}`
- `textbee://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `textbee://{apikey}/{phone_no}?device={device_id}`
- `textbee://{apikey}/{phone_no}?sim=2`
- `textbee://{apikey}/{phone_no}?delay=30m`
- `textbee://?key={apikey}&to={phone_no1},{phone_no2}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                                                                                    |
| -------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Yes      | Your textbee API key. It can also be given with `?key=`.                                                                                                                                                                                                       |
| phone_no | Yes      | The phone number to send to, for example `+15555550123`. Add as many as you like, separated by a slash. You can also use `?to=` with commas between the numbers. A number written without `+` and its country code is read in the country of the device's SIM. |
| device   | No       | The Device ID of the device that sends the message. When it is not set, textbee uses your default device.                                                                                                                                                      |
| sim      | No       | The SIM that sends the message: `1` for the first SIM, `2` for the second one (up to `8`). When it is not set, the device uses its default SIM.                                                                                                                |
| delay    | No       | Send the message later: a duration such as `30m`, `2h`, `1d` or `1h30m`, or a fixed time in ISO 8601 such as `2026-12-24T09:00:00Z`. `?schedule=` is another name for it.                                                                                      |
| batch    | No       | `yes` (the default) hands up to 50 phone numbers to textbee in one request. `no` sends one request per phone number.                                                                                                                                           |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send an SMS to one phone number:

```bash
# Replace txb_abc123 with your API key
# Replace +15555550123 with the phone number to send to
apprise -vv -t "Backup" -b "The nightly backup finished." \
    textbee://txb_abc123/+15555550123
```

Send the same notification to two phone numbers:

```bash
apprise -vv -b "The website is down." \
    textbee://txb_abc123/+15555550123/+15555550124
```

Choose the device and the SIM that send the message:

```bash
apprise -vv -b "Disk space is low." \
    "textbee://txb_abc123/+15555550123?device=6750f0c2a1b2c3d4e5f60718&sim=2"
```

Send the message 30 minutes after the notification:

```bash
apprise -vv -b "Reminder: the maintenance window starts now." \
    "textbee://txb_abc123/+15555550123?delay=30m"
```

Send the message at a fixed time, read in Berlin time:

```bash
apprise -vv -b "Happy holidays from the team." \
    "textbee://txb_abc123/+15555550123?delay=2026-12-24T09:00:00&tz=Europe/Berlin"
```

Keep a long notification, such as the changes on a watched web page, to one message:

```bash
apprise -vv -b "$(cat changes.txt)" \
    "textbee://txb_abc123/+15555550123?overflow=truncate"
```

Use a YAML configuration file:

```yaml
urls:
  - textbee://:
      key: txb_abc123
      to: +15555550123, +15555550124
      device: 6750f0c2a1b2c3d4e5f60718
      sim: 2
```
