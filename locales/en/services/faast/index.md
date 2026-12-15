---
title: "Faast Notifications"
description: "Legacy page for Faast, a notification service that Apprise no longer supports. Shows the old URL format, which used your authorization token."
sidebar:
  label: "Faast"

source: http://www.faast.io/
schemas:
  - faast

has_image: true
sample_urls:
  - faast://{authorizationtoken}

ended: 2022
---

:::note

## Service End Reason

Unknown

💡The Service was removed from Apprise in [apprise/1022](https://github.com/caronc/apprise/issues/1222)
:::

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

There isn't too much configuration for Faast notifications. The message is basically just passed to your online Faast account and then gets relayed to your device(s) you've setup from there.

## Syntax

Valid syntax is as follows:

- `faast://{authorizationtoken}`

## Parameter Breakdown

| Variable           | Required | Description                                                      |
| ------------------ | -------- | ---------------------------------------------------------------- |
| authorizationtoken | Yes      | The authorization token associated with your Faast account.      |
| image              | No       | Associate an image with the message. By default this is enabled. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a Faast notification

```bash
# Assuming our {authorizationtoken} is abcdefghijklmnop-abcdefg
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   faast://abcdefghijklmnop-abcdefg
```
