---
title: "Faraz SMS Notifications"
description: "Send SMS messages through Faraz SMS to one or more Iranian mobile numbers using your API key and sender line number."
sidebar:
  label: "Faraz SMS"

source: https://farazsms.com/

schemas:
  - farazsms

has_sms: true

body_formats:
  - text

keywords: "iranpayamak"

sample_urls:
  - farazsms://{apikey}/{from_phone}/{to_phone}
  - farazsms://{apikey}/{from_phone}/{to_phone1}/{to_phone2}/{to_phoneN}
  - farazsms://{apikey}/{from_phone}/{to_phone}?batch=yes

limits:
  max_chars: 160
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[Faraz SMS](https://farazsms.com/) sends your notifications as SMS messages to Iranian mobile numbers. A notification title is added to the start of the message, because an SMS has no title of its own.

## Account Setup

1. Sign in to your panel at [farazsms.com](https://farazsms.com/).
2. Open **Web Service**, then **Access Keys**, and generate a key. This is your `{apikey}`.
3. Note the sender line number assigned to you, such as `90008361` or `3000505`. This is your `{from_phone}`.

The [Faraz SMS API documentation](https://docs.farazsms.com/) covers the service in more detail.

## Syntax

Valid syntax is as follows:

- `farazsms://{apikey}/{from_phone}/{to_phone}`
- `farazsms://{apikey}/{from_phone}/{to_phone1}/{to_phone2}/{to_phoneN}`
- `farazsms://{apikey}?from={from_phone}&to={to_phone1},{to_phone2}`

## Parameter Breakdown

| Variable      | Required | Description                                                                                                                                                |
| ------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey        | Yes      | The access key generated in your Faraz SMS panel. You can also set it with `?key=`.                                                                        |
| from_phone    | Yes      | The sender line number assigned to your account. You can also set it with `?from=`.                                                                        |
| to_phone      | Yes      | One or more Iranian mobile numbers to notify. `09120000000`, `9120000000` and `+989120000000` all reach the same phone. You can also set them with `?to=`. |
| batch         | No       | Set this to `yes` to send up to 100 phone numbers in one request. The default is `no`, which sends one request per phone number.                           |
| number_format | No       | How the digits in your message are written. Use `english` for `0123456789` or `persian` for Persian digits. The default is `english`.                      |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send an SMS message:

```bash
# Assuming our {apikey} is MyApiKey123
# Assuming our {from_phone} is 90008361
# Assuming our {to_phone} is 09120000000
apprise -vv -t "Server Alert" -b "CPU usage exceeded 95%" \
   "farazsms://MyApiKey123/90008361/09120000000"
```

Notify two phones with a single request:

```bash
apprise -vv -b "Deployment completed" \
   "farazsms://MyApiKey123/90008361/09120000001/09120000002?batch=yes"
```

Write the digits in your message in Persian:

```bash
apprise -vv -b "Your order 1234 is ready" \
   "farazsms://MyApiKey123/90008361/09120000000?number_format=persian"
```
