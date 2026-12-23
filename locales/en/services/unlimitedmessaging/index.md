---
title: "Unlimited Messaging Notifications"
description: "Send WhatsApp messages, emails and SMS through Unlimited Messaging, from your own WhatsApp number, mailbox or Android phone, to one or more phone numbers and email addresses."
sidebar:
  label: "Unlimited Messaging"

source: https://unlimitedmessaging.app/

schemas:
  - umsg
  - unlimitedmessaging

has_sms: true
has_email: true
has_chat: true
has_attachments: true

body_formats:
  - text: default
  - html

sample_urls:
  - umsg://{token}/{target}
  - umsg://{account}@{token}/{target}

limits:
  max_chars: 1600
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Create an account at [Unlimited Messaging](https://unlimitedmessaging.app/) (the free plan is enough) and link at least one account from the dashboard: a WhatsApp number (by QR code), a mailbox (IMAP/SMTP) or an Android phone (with the free open source [Android app](https://github.com/UnlimitedMessaging/unlimited-messaging-android)).

Then create an API token from the [API page](https://app.unlimitedmessaging.app/api) of the dashboard: this is your `{token}`.

The target decides the channel: a phone number goes out on WhatsApp or SMS (whichever account is linked, or the one given as `{account}`), an email address goes out by email. With an email, the notification title becomes the subject (a default subject is used when there is no title); with a phone number, it is placed at the top of the message. HTML content keeps its formatting in an email, while a phone number always receives plain text.

Files can be attached when your [plan](https://unlimitedmessaging.app/pricing) includes them. An email carries every file; a phone number gets the first file with the message and each other file in a message of its own. If your plan does not include files, a message with text is still sent without them (a notification made only of files fails), and Apprise stops trying to send files for a day.

## Syntax

Valid syntax is as follows:

- `umsg://{token}/{target}`
- `umsg://{token}/{target1}/{target2}/{targetN}`
- `umsg://{account}@{token}/{target}`

`unlimitedmessaging://` can be used instead of `umsg://`.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                        |
| -------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Yes      | Your API token, created from the [API page](https://app.unlimitedmessaging.app/api) of the dashboard.                                              |
| target   | Yes      | A phone number in international format, or an email address. You can specify as many as you wish.                                                  |
| account  | No       | The ID of the linked account that sends the message (a WhatsApp number, a mailbox or an Android phone). Without it, one is picked for the channel. |
| to       | No       | An alias to `targets`, handy in YAML configuration. Use commas to separate multiple entries.                                                       |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a WhatsApp or SMS message and an email at once:

```bash
# Assuming our {token} is ak_abcd1234
# Assuming we want to notify +33 6 12 34 56 78 and ops@example.com
apprise -vv -t "Backup failed" -b "The nightly backup stopped at 03:12" \
   umsg://ak_abcd1234/+33612345678/ops@example.com
```

Send a photo along with the message:

```bash
apprise -vv -b "Someone is at the front door" --attach=/path/to/door.jpg \
   umsg://ak_abcd1234/+33612345678
```
