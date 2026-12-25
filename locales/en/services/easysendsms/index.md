---
title: "EasySendSMS Notifications"
description: "Send SMS alerts using the EasySendSMS REST API."
sidebar:
  label: "EasySendSMS"

source: https://www.easysendsms.com

schemas:
  - easysendsms

has_sms: true

body_formats:
  - text

sample_urls:
  - easysendsms://{apikey}/{sender}/{phone_no}
  - easysendsms://{apikey}/{sender}/{phone_no1}/{phone_no2}

limits:
  - name: "Plain Text"
    max_chars: 765
  - name: "Unicode"
    max_chars: 335
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

EasySendSMS is an SMS gateway that lets applications send text messages through
a REST API. Use this notification service to send monitoring alerts, application
notifications, and other SMS messages to authorized recipients.

## Account Setup

1. Create an account at [EasySendSMS](https://www.easysendsms.com).
2. Open Account Settings in the customer dashboard and generate a REST API key.
3. Choose a sender ID permitted for your recipient's destination.
4. Ensure the account has sufficient credits.

See the [REST API documentation](https://www.easysendsms.com/rest-api) for
account requirements and API details.

## Syntax

- `easysendsms://{apikey}/{sender}/{phone_no}`
- `easysendsms://{apikey}/{sender}/{phone_no1}/{phone_no2}`

Phone numbers must include the country code. A leading `+` is optional.

URL-encode reserved characters in the API key and sender ID. For example, a literal plus sign within an API key is represented by `%2B`.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                                  |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| apikey   | Yes      | REST API key. You can also supply it with `?key=`.                                                                                                                                                           |
| sender   | Yes      | Authorized sender ID: up to 11 characters of text, or up to 15 digits for a numeric sender. You can also supply it with `?from=`.                                                                            |
| phone_no | Yes      | International recipient number. Add multiple recipients separated by slashes, or use `?to=` with comma-separated numbers.                                                                                    |
| unicode  | No       | Send every message as Unicode, which lowers the message limit to 335 characters. Set this to `yes` when you split or shorten long messages that hold emoji or other special characters. The default is `no`. |
| batch    | No       | Send to up to 30 recipients in each request instead of one request per recipient. The default is `no`.                                                                                                       |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Message Handling

- Plain text and Unicode are selected automatically.
- A title supplied to Apprise is included in the message body.
- Each recipient receives a separate request unless you add `?batch=yes`. Duplicate numbers are removed.
- An invalid phone number is skipped with a warning. The other recipients are still notified.
- Acceptance by the API confirms submission, not handset delivery.

## Message Length

EasySendSMS accepts up to five SMS parts for each message. That is 765 characters of basic SMS text, or 335 characters when the message holds an emoji or any other character outside the basic SMS alphabet. Some symbols, such as `€`, `[` and `{`, count as two.

A longer message is passed along as is, and EasySendSMS refuses it. Add `?overflow=truncate` or `?overflow=split` to shorten or split it at 765 characters. For messages with emoji or other special characters, also add `?unicode=yes` so that this happens at 335 characters instead.

## Retries

When you add `?retry=`, Apprise sends again only to the recipients that failed. EasySendSMS asks that a message is not sent again after one of its server errors, so Apprise does not retry those. It also does not retry when EasySendSMS never answered, because the message may already be on its way.

## Examples

Send a text alert (replace the fictional key, sender, and recipient first):

```bash
apprise -b "Server backup completed" \
    'easysendsms://EXAMPLE_KEY/Alert/15555550123'
```

Notify several recipients with one request:

```bash
apprise -b "Server backup completed" \
    'easysendsms://EXAMPLE_KEY/Alert/15555550123/15555550124?batch=yes'
```

Split a long message that holds special characters:

```bash
apprise -b "$(cat report.txt)" \
    'easysendsms://EXAMPLE_KEY/Alert/15555550123?unicode=yes&overflow=split'
```

For a local YAML configuration, keep the file private and quote phone numbers:

```yaml
urls:
  - easysendsms://:
      key: "EXAMPLE_KEY"
      from: "Alert"
      to: "15555550123,15555550124"
```

Do not publish configuration files containing real API keys.
