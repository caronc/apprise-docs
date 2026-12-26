---
title: "WAYVZ SMS Notifications"
description: "Send SMS to one or more phone numbers through the WAYVZ SMS API with your API key and a sender ID."
sidebar:
  label: "WAYVZ SMS"

source: https://api.wayvzgroup.com

schemas:
  - wayvz

has_sms: true

sample_urls:
  - wayvz://{sender}@{apikey}/{phone_no}

limits:
  max_chars: 670
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Create an account at [api.wayvzgroup.com/signup](https://api.wayvzgroup.com/signup).
2. In the dashboard, create an API key. Keys that start with `sk_live_` send real messages. Keys that start with `sk_test_` are a sandbox: messages are simulated and never charged, so you can try Apprise without sending anything.
3. Use a sender ID registered on your account where the destination country requires one.

:::note
A message can use up to 10 SMS parts. Apprise keeps each message to 670 characters so it always fits, even when the text needs Unicode (for example Arabic or emoji).
:::

## Syntax

Valid syntax is as follows:

- `wayvz://{sender}@{apikey}/{phone_no}`
- `wayvz://{sender}@{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `wayvz://{apikey}/{phone_no}?from={sender}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                          |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| apikey   | Yes      | Your WAYVZ API key. It starts with `sk_live_` or `sk_test_`.                                                                         |
| sender   | Yes      | The sender ID: up to 11 letters or digits, or a phone number of up to 15 digits. It can also be given as `from=` or `source=`.       |
| phone_no | Yes      | One or more phone numbers in international format to notify. They can also be given as `to=`. Up to 1,000 numbers go in one request. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a WAYVZ SMS notification:

```bash
# Assuming our {apikey} is sk_test_abcdef
# Assuming our {sender} is WAYVZ
# Assuming we want to notify +971501234567
apprise -vv -t "Test Title" -b "Test Message" \
   wayvz://WAYVZ@sk_test_abcdef/971501234567
```

Notify more than one phone number:

```bash
apprise -vv -t "Test Title" -b "Test Message" \
   wayvz://WAYVZ@sk_test_abcdef/971501234567/15551234567
```
