---
title: "easysendsms Notifications"
description: "Send SMS alerts using the easysendsms REST API."
sidebar:
  label: "easysendsms"

source: https://www.easysendsms.com

schemas:
  - easysendsms

has_sms: true
has_attachments: false
has_image: false

sample_urls:
  - easysendsms://{apikey}/{sender}/{phone_no}
  - easysendsms://{apikey}/{sender}/{phone_no1}/{phone_no2}

limits:
  - name: "Body"
    max_chars: 765
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

easysendsms is an SMS gateway that lets applications send text messages through
a REST API. Use this notification service to send monitoring alerts, application
notifications, and other SMS messages to authorized recipients.

## Account Setup

1. Create an account at [easysendsms](https://www.easysendsms.com).
2. Open Account Settings in the customer dashboard and generate a REST API key.
3. Choose a sender ID permitted for your recipient's destination.
4. Ensure the account has sufficient credits.

See the [REST API documentation](https://www.easysendsms.com/rest-api) for
account requirements and API details.

## Syntax

- `easysendsms://{apikey}/{sender}/{phone_no}`
- `easysendsms://{apikey}/{sender}/{phone_no1}/{phone_no2}`

Phone numbers must include the country code. Write them as international
digits, with an optional leading plus sign. The plugin removes the plus sign
before submitting to the REST API.

URL-encode reserved characters in the API key and sender ID. For example,
a literal plus sign within an API key is represented by `%2B`.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                     |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Yes      | REST API key. You can also supply it with `?key=`.                                                                              |
| sender   | Yes      | Authorized sender ID: up to 11 alphanumeric characters or 15 digits for a numeric sender. You can also supply it with `?from=`. |
| phone_no | Yes      | International recipient number. Add multiple recipients separated by slashes, or use `?to=` with comma-separated numbers.       |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Message Handling

- Plain text and Unicode are selected automatically.
- A title supplied to Apprise is included in the message body.
- Each recipient receives a separate request; duplicate numbers are removed.
- The API supports up to five SMS parts: 765 GSM septets or 335 UTF-16 code
  units. GSM extension characters and some Unicode characters use two units.
- Acceptance by the API confirms submission, not handset delivery.
- HTTPS certificate verification remains enabled and HTTP redirects are not
  followed.
- The plugin does not retry ambiguous failures, including timeouts and API
  errors 4008 and 4009. Apprise retries, if enabled, can retry rate-limited
  requests while skipping recipients already accepted by the API.

## Examples

Send a text alert (replace the fictional key, sender, and recipient first):

```bash
apprise -b "Server backup completed" \
    'easysendsms://EXAMPLE_KEY/Alert/15555550123'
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
