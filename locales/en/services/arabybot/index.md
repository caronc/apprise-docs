---
title: "ArabyBot Notifications"
description: "Send WhatsApp messages to one or more phone numbers through ArabyBot, with free text or approved message templates."
sidebar:
  label: "ArabyBot"

source: https://arabybot.com

schemas:
  - arabybot

has_chat: true

body_formats:
  - text

sample_urls:
  - arabybot://{apikey}/{phone_no}
  - arabybot://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}
  - arabybot://{apikey}/{phone_no}?template={template}&:body=1

limits:
  - name: "Free Text"
    max_chars: 4096
  - name: "Template"
    max_chars: 1024
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[ArabyBot](https://arabybot.com/?lang=en) connects a business to WhatsApp through Meta's official API. Apprise sends from the WhatsApp number that is connected to your account.

1. Sign in to your [ArabyBot dashboard](https://app.arabybot.com/) and connect a WhatsApp number.
2. Open **Developer tools** and create a send key. It starts with `abk_` and is shown once. This is your `{apikey}`.

:::note
Your ArabyBot plan needs to include the Send API.
:::

### Free Text or a Template

WhatsApp only delivers free text within 24 hours of the last message the person sent to your number. To notify someone at any other time, use a template that Meta approved for your account and name it with `?template=`.

Every variable in the template needs a value. Write each one as `:{variable}={value}`, where `{variable}` is its number or its name:

- `:1=db01` puts `db01` in `{{1}}`.
- `:body=2` puts the message in `{{2}}`.
- `:type=3` puts the notification type (`info`, `success`, `warning` or `failure`) in `{{3}}`.

:::note
A single template value holds up to 1024 characters and cannot contain line breaks, so Apprise places the title and message on one line. Attachments are not supported.
:::

## Syntax

Valid syntax is as follows:

- `arabybot://{apikey}/{phone_no}`
- `arabybot://{apikey}/{phone_no1}/{phone_no2}/{phone_noN}`
- `arabybot://{apikey}/{phone_no}?from={from_phone_no}`
- `arabybot://{apikey}/{phone_no}?template={template}&lang={lang}&:body=1`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| apikey   | Yes      | Your ArabyBot send key. It starts with `abk_`. It can also be given with `?key=`.                                                          |
| phone_no | Yes      | The phone number to notify, including the country code. Add as many as you like, separated by a slash. They can also be given with `?to=`. |
| from     | No       | The WhatsApp number to send from when your account has more than one. When not set, ArabyBot uses the key's own number.                    |
| template | No       | The name of an approved template. When not set, the message is sent as free text.                                                          |
| lang     | No       | The language code of the template, such as `en` or `ar`. It is only needed when the same template name exists in more than one language.   |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send free text to one phone number:

```bash
# Replace the abk_ value with your send key
# Replace 15555550100 with the phone number to notify
apprise -vv -b "Backup complete." \
    arabybot://abk_0123456789abcdef0123456789abcdef0123456789abcdef/15555550100
```

Send to two phone numbers:

```bash
apprise -vv -t "Alert" -b "Something happened." \
    arabybot://abk_0123456789abcdef0123456789abcdef0123456789abcdef/15555550100/15555550101
```

Send an approved template called `server_alert`, whose text is `Server {{1}} reports: {{2}}`:

```bash
apprise -vv -b "The disk is 95% full." \
    "arabybot://abk_0123456789abcdef0123456789abcdef0123456789abcdef/15555550100?template=server_alert&lang=en&:1=db01&:body=2"
```
