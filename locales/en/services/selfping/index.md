---
title: "SelfPing Notifications"
description: "Send text messages to your own phone through SelfPing with just an API key. Long notifications can be split across several texts."
sidebar:
  label: "SelfPing"

source: https://www.selfping.com

schemas:
  - selfping

has_sms: true

body_formats:
  - text

sample_urls:
  - selfping://{apikey}

limits:
  max_chars: 1600
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[SelfPing](https://www.selfping.com) sends your notifications as a text message (SMS) to your own phone. There is no app to install and no SMS provider account to set up.

:::note
An API key can only text the phone number that created it, so there is no recipient to configure. SelfPing cannot be used to text other people.
:::

## Account Setup

1. Sign in at [selfping.com/dashboard](https://www.selfping.com/dashboard) with your phone number. A code is sent to that phone to confirm it is yours.
2. Copy the API key shown on the dashboard. This is your `{apikey}`.

The free plan includes 10 texts a month. Paid plans start at $5 a month for 100 texts. Each notification Apprise sends uses one text.

:::caution
Anyone who has your API key can send texts to your phone and use up your monthly texts. Keep it private. You can generate a new key from the dashboard, which stops the old one from working.
:::

## Message Length

A message can be up to 1,600 characters. Apprise places the title above the body, since SelfPing has no separate title field.

By default Apprise sends a longer message as it is, and SelfPing trims it to 1,600 characters. That still uses one text. Add `?overflow=split` to send it as several texts instead, each of which uses a text from your plan.

A notification of 160 characters or fewer fits in a single SMS, which is the easiest to read on a lock screen.

## Limits

When your monthly texts are used up, SelfPing answers with error `429` and Apprise reports the notification as failed. The texts refill on the 1st of each month. Sending too quickly also returns `429`.

If the text could not be delivered, SelfPing answers with error `502` and does not count it against your plan.

## Syntax

Valid syntax is as follows:

- `selfping://{apikey}`
- `selfping://?key={apikey}`

## Parameter Breakdown

| Variable | Required | Description                                                                                |
| -------- | -------- | ------------------------------------------------------------------------------------------ |
| apikey   | Yes      | The API key from your SelfPing dashboard. It can also be given with `?key=` or `?apikey=`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a text to your phone:

```bash
# Replace abcdefghijklmnopqrstuv with your API key
apprise -vv -t "Backup" -b "The nightly backup finished." \
    selfping://abcdefghijklmnopqrstuv
```

Send a long notification as several texts:

```bash
apprise -vv -b "$(cat report.txt)" \
    "selfping://abcdefghijklmnopqrstuv?overflow=split"
```

Use a YAML configuration file:

```yaml
urls:
  - selfping://abcdefghijklmnopqrstuv:
      tag: alerts
```
