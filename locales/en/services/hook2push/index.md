---
title: "hook2push Notifications"
description: "Send push notifications to the hook2push app on your iPhone, iPad or Mac, with secured endpoints, tap-to-open links and Time Sensitive alerts."
sidebar:
  label: "hook2push"

source: https://hook2push.com

schemas:
  - hook2push

body_formats:
  - text

sample_urls:
  - hook2push://{token}
  - hook2push://{secret}@{token}

limits:
  - name: "Title"
    max_chars: 120
  - name: "Body"
    max_chars: 1000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Install the [hook2push](https://hook2push.com) app on your iPhone, iPad or Mac and sign in.
1. Create an endpoint in the app or at [app.hook2push.com](https://app.hook2push.com) and copy its URL. It looks like `https://hook2push.com/h/{token}`. Treat it like a password.
1. If you switched the endpoint to **Secured**, also copy its secret (it starts with `whsec_`).

## Syntax

Valid syntax is as follows:

- `hook2push://{token}`
- `hook2push://{secret}@{token}`

You can also paste the endpoint URL from the hook2push app straight into Apprise:

- `https://hook2push.com/h/{token}`

## Parameter Breakdown

| Variable | Required | Description                                                                                        |
| -------- | -------- | -------------------------------------------------------------------------------------------------- |
| token    | Yes      | The endpoint token, the last part of your endpoint URL.                                            |
| secret   | No       | The endpoint secret. Only needed for a Secured endpoint. It can also be given as `?secret=`.       |
| click    | No       | An `https://` link that opens when the notification is tapped.                                     |
| urgent   | No       | Sends the notification as Time Sensitive so it can break through Focus modes. The default is `no`. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a hook2push notification:

```bash
# Assuming our {token} is 0123456789abcdef0123456789abcdef
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   hook2push://0123456789abcdef0123456789abcdef
```

Send a Time Sensitive notification to a Secured endpoint, with a link to open:

```bash
# Assuming our {secret} is whsec_abcdef123456
# Assuming our {token} is 0123456789abcdef0123456789abcdef
apprise -vv -t "Backup Failed" -b "Disk full on nas01" \
   "hook2push://whsec_abcdef123456@0123456789abcdef0123456789abcdef?urgent=yes&click=https://example.com"
```
