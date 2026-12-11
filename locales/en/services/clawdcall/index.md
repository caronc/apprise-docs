---
title: "ClawdCall Notifications"
description: "Get your notifications as a phone call, read out by an AI voice agent."
sidebar:
  label: "ClawdCall"

source: https://clawdcall.com

schemas:
  - clawdcall

body_formats:
  - text

sample_urls:
  - clawdcall://{apikey}/{phone_no}
  - clawdcall://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}

limits:
  max_chars: 4000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[ClawdCall](https://clawdcall.com) places a real phone call, and an AI voice agent reads your notification to whoever answers. It suits urgent alerts that are too easy to miss as a text.

:::caution
Every call uses paid minutes (a free account starts with 5). Only call your own number, or someone who has agreed to receive these calls.
:::

## Account Setup

1. Sign up at [app.clawdcall.com/signup](https://app.clawdcall.com/signup) and verify your phone number.
2. Copy the API key you are given. It looks like `sk_live_abcdef123456`.

## Syntax

Valid syntax is as follows:

- `clawdcall://{apikey}/{phone_no}`
- `clawdcall://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`

Each phone number gets its own call. Write phone numbers in international form, starting with a `+` and the country code (for example `+15551234567`).

## Parameter Breakdown

| Variable | Required | Description                                                                                                          |
| -------- | -------- | -------------------------------------------------------------------------------------------------------------------- |
| apikey   | Yes      | Your ClawdCall API key. It can also be given as `?key=`.                                                             |
| phone_no | Yes      | The phone number to call. More than one can be given. They can also be given as `?to=`, separated by commas.         |
| intro    | No       | The first thing the voice agent says when the call is answered. When left out, ClawdCall picks its own opening line. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Call a phone number with a notification:

```bash
# Assuming our {apikey} is sk_live_abcdef123456
# Assuming the {phone_no} we wish to call is +15551234567
apprise -vv -t "Backup Failed" -b "The nightly backup of db1 did not finish." \
   clawdcall://sk_live_abcdef123456/+15551234567
```

Call two phone numbers, and choose how the call opens:

```bash
apprise -vv -b "The payments service has been down for 10 minutes." \
   "clawdcall://sk_live_abcdef123456/+15551234567/+15557654321?intro=Urgent+alert+from+Apprise"
```
