---
title: "Seven Notifications"
description: "Send SMS to one or more phone numbers through the Seven (seven.io) gateway with your access token, with optional flash messages and labels."
sidebar:
  label: "Seven"

source: https://www.seven.io/

schemas:
  - seven

has_sms: true

sample_urls:
  - seven://{token}/{target}

limits:
  max_chars: 160
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Signup [from here](https://www.seven.io/). It is from the device you can access its web interface and configure your access token.

## Syntax

Valid syntax is as follows:

- `seven://{token}/{target}`

## Parameter Breakdown

| Variable | Required | Description                                                             |
| -------- | -------- | ----------------------------------------------------------------------- |
| token    | Yes      | This is your generated Access Token associated with your Seven account. |
| target   | Yes      | One or more phone number(s) you wish to send your notification to.      |
| flash    | No       | Flash mode (default is `no` ); specify `yes` to enable                  |
| label    | No       | Defines a label                                                         |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a Seven notification:

```bash
# Assuming our {AccessToken} is abcd123
# Assuming we want to notify 555221237, and +18005551234
# Test out the changes with the following command:
apprise -t "Test Title" -b "Test Message" \
 seven://abcd123/555221237/+18005551234

```
