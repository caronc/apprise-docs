---
title: "GatewayAPI Notifications"
description: "Send SMS notifications using GatewayAPI."
sidebar:
  label: "GatewayAPI"

source: https://gatewayapi.com

schemas:
  - gatewayapi

has_sms: true

body_formats:
  - text

sample_urls:
  - gatewayapi://{apikey}/{phone_no}
  - gatewayapi://{sender}@{apikey}/{phone_no}
  - gatewayapi://{sender}@{apikey}/{phone_no1}/{phone_no2}

limits:
  max_chars: 39015
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

GatewayAPI is an SMS gateway that delivers text messages to phones around the world.

## Account Setup

1. Create an account at [GatewayAPI](https://gatewayapi.com) and add credit to it.
2. Sign in to your dashboard. This is [app.gatewayapi.com](https://app.gatewayapi.com), or [app.gatewayapi.eu](https://app.gatewayapi.eu) if your account is on the EU platform.
3. Generate a new API token and copy it.

An API token only works on the platform it was created on. Add `?region=eu` to your Apprise URL if yours came from the EU dashboard.

See the [GatewayAPI documentation](https://gatewayapi.com/docs/message/overview/) for more details.

## Syntax

- `gatewayapi://{apikey}/{phone_no}`
- `gatewayapi://{sender}@{apikey}/{phone_no}`
- `gatewayapi://{sender}@{apikey}/{phone_no1}/{phone_no2}`

Phone numbers must include the country code. A leading `+` is optional.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                        |
| -------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Yes      | Your API token. You can also supply it with `?key=`.                                                                                                                                               |
| phone_no | Yes      | The phone number to notify. Separate several with slashes, or use `?to=` with a comma between each one.                                                                                            |
| sender   | No       | The name or number the message comes from, 3 to 18 characters long. Phones usually show up to 11 letters and digits, or 15 digits. The default is `Apprise`. You can also supply it with `?from=`. |
| region   | No       | The platform your account is on, either `com` or `eu`. The default is `com`.                                                                                                                       |
| priority | No       | Either `normal` or `urgent`. An `urgent` message is delivered ahead of others, and may cost more. The default is `normal`.                                                                         |
| batch    | No       | Send to up to 1000 phone numbers in each request instead of one request per phone number. The default is `no`.                                                                                     |

Some countries only accept a sender that was registered first. Check the rules of the country you are sending to if your messages do not arrive.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Message Handling

- A long message is sent as several SMS parts, and GatewayAPI charges for each part.
- An invalid phone number is skipped with a warning. The others are still notified.
- With `?batch=yes`, GatewayAPI accepts or refuses all of the phone numbers in a request together.
- A successful notification means GatewayAPI accepted the message. The GatewayAPI dashboard shows if it reached the phone.

## Examples

Send an SMS:

```bash
# Assuming our {apikey} is abc123
# Assuming our {phone_no} is +1 555 555 0123
apprise -vv -b "Server backup completed" \
    "gatewayapi://abc123/15555550123"
```

Choose who the message comes from:

```bash
apprise -vv -b "Server backup completed" \
    "gatewayapi://Backups@abc123/15555550123"
```

Notify two phone numbers with one request, using an account on the EU platform:

```bash
apprise -vv -b "Server backup completed" \
    "gatewayapi://Backups@abc123/15555550123/15555550124?region=eu&batch=yes"
```
