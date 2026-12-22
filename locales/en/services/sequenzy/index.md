---
title: "Sequenzy Notifications"
description: "Send email through the Sequenzy transactional API from your verified sending domain to one or more recipients, with CC, BCC, Reply-To and attachments."
sidebar:
  label: "Sequenzy"

source: https://sequenzy.com/

schemas:
  - sequenzy

has_email: true
has_attachments: true

body_formats:
  - html

sample_urls:
  - sequenzy://{apikey}:{from_email}
  - sequenzy://{apikey}:{from_email}/{to_email}
  - sequenzy://{apikey}:{from_email}/{to_email1}/{to_email2}/{to_email3}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Create an account at [sequenzy.com](https://sequenzy.com/).
2. Verify the domain you want to send from in your Sequenzy dashboard. Your _From_ address must use a verified domain.
3. From **Settings -> API Keys**, create an API key with the **transactional send** permission.

## Syntax

Valid syntax is as follows:

- `sequenzy://{apikey}:{from_email}`
- `sequenzy://{apikey}:{from_email}/{to_email}`
- `sequenzy://{apikey}:{from_email}/{to_email1}/{to_email2}/{to_email3}`

## Parameter Breakdown

| Variable   | Required | Description                                                                                                                                                          |
| ---------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey     | Yes      | The API key you created in your Sequenzy dashboard.                                                                                                                  |
| from_email | Yes      | The email address the message comes from (the _From_ address). It **must** use a domain you verified with Sequenzy. A name can be added as `A User<user@email.com>`. |
| to_email   | No       | One or more email addresses to send to (the _To_ address). If none is given, the _from_email_ is used instead.                                                       |
| cc         | No       | The _Carbon Copy_ (CC:) addresses. An address that is also a recipient or in the BCC list is left out of the CC list automatically.                                  |
| bcc        | No       | The _Blind Carbon Copy_ (BCC:) addresses. An address that is also a recipient is left out of the BCC list automatically.                                             |
| name       | No       | The name shown with the `{from_email}` address. You can also use the `A User<user@email.com>` form in `from=`, which takes priority over `name=`.                    |
| reply      | No       | One or more Reply-To addresses. Separate more than one with a space and/or a comma.                                                                                  |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a Sequenzy notification:

```bash
# Assuming our {apikey} is seq_live_abc123
# Assuming our verified domain is example.com, we might want to
#  set our {from_email} to noreply@example.com
# Assuming our {to_email} is someone@example.org
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   sequenzy://seq_live_abc123:noreply@example.com/someone@example.org
```

Send to more than one address, with a Reply-To address:

```bash
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   "sequenzy://seq_live_abc123:noreply@example.com/one@example.org/two@example.org?reply=support@example.com"
```
