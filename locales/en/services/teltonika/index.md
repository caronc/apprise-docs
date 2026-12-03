---
title: "Teltonika Notifications"
description: "Send SMS messages from your own Teltonika router or gateway, with no SMS provider needed."
sidebar:
  label: "Teltonika"

source: https://teltonika-networks.com/

schemas:
  - teltonika: insecure
  - teltonikas

has_sms: true
has_selfhosted: true

sample_urls:
  - teltonikas://{user}:{password}@{hostname}/{phone_no}
  - teltonikas://{user}:{password}@{hostname}:{port}/{phone_no1}/{phone_no2}
  - teltonikas://{user}:{password}@{hostname}/{phone_no}?modem={modem}

limits:
  max_chars: 459
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

Teltonika routers and gateways with a SIM card (such as the RUT, RUTX, RUTM, RUTC and TRB series) can send SMS messages themselves. Apprise signs in to the router's web API and asks it to send the message, so no SMS provider or account is needed.

## Account Setup

1. Make sure the router runs RutOS 7.6 or newer and has a working SIM card that can send SMS messages.
2. Use the same username and password you sign in to the router's web page with (such as `admin`). Another user works too, as long as it may send messages (**System** > **Administration** > **User Settings**).
3. Two-factor sign-in must be turned off for that user, since Apprise cannot answer the extra prompt.

## Syntax

Valid syntax is as follows:

- `teltonikas://{user}:{password}@{hostname}/{phone_no}`
- `teltonikas://{user}:{password}@{hostname}:{port}/{phone_no}`
- `teltonikas://{user}:{password}@{hostname}/{phone_no1}/{phone_no2}/{phone_noN}`
- `teltonikas://{user}:{password}@{hostname}/{phone_no}?modem={modem}`

`teltonika://` uses port 80 (and is not encrypted) while `teltonikas://` secures the connection and defaults to port 443. Routers come with their own self-signed certificate, so add `?verify=no` to `teltonikas://` unless you have installed a trusted one.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                              |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| user     | Yes      | The username you sign in to the router with.                                                                                                                             |
| password | Yes      | The password for that user.                                                                                                                                              |
| hostname | Yes      | The router's address, such as `192.168.1.1`.                                                                                                                             |
| port     | No       | The port the router's web page is reached on, if it is not the default.                                                                                                  |
| phone_no | Yes      | The phone number to send the SMS to, including the country code. Several numbers can be listed.                                                                          |
| modem    | No       | The modem to send from, such as `1-1` or `2-1`. Apprise uses the router's primary modem when this is left out, so it is only needed on routers with more than one modem. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send an SMS through the router at `192.168.1.1`:

```bash
# Replace admin and MyPassword with your router login
# and 15551234567 with the phone number to send to
apprise -vv -b "The main server is not responding." \
    "teltonikas://admin:MyPassword@192.168.1.1/15551234567?verify=no"
```

Send to two phone numbers from the router's second modem:

```bash
apprise -vv -b "Backup complete." \
    "teltonikas://admin:MyPassword@192.168.1.1/15551234567/15557654321?modem=2-1&verify=no"
```
