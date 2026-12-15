---
title: "ServerChan Notifications"
description: "Send notifications through ServerChan with your sendkey. Turbo, ServerChan3 and Max keys all work, and Apprise picks the right server for you."
sidebar:
  label: "ServerChan"

source: https://sct.ftqq.com/

schemas:
  - schan

sample_urls:
  - schan://{sendkey}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Register your own account on the [ServerChan Official Website](https://sct.ftqq.com/). After configure the notify channel, you will be provided the sendkey/token used for notifications.

Apprise accepts the sendkey from every ServerChan edition, and picks the right server from how the key starts:

- **ServerChan Turbo** ([sct.ftqq.com](https://sct.ftqq.com/)): keys usually start with `SCT`.
- **ServerChan3** ([sc3.ft07.com](https://sc3.ft07.com/)): keys start with `sctp`.
- **ServerChan Max** ([max.ft07.com](https://max.ft07.com/)): keys start with `scx-` and are case-sensitive, so copy them exactly.

## Syntax

Valid syntax is as follows:

- `schan://{sendkey}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                         |
| -------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| sendkey  | Yes      | This is token provided to you through your ServerChan account. Turbo (`SCT...`), ServerChan3 (`sctp...`) and Max (`scx-...`) keys are all accepted. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a ServerChan notification:

```bash
# Assume:
#  - our {sendkey} is ABC123
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   schan://ABC123
```

Send a ServerChan Max notification:

```bash
# Assume:
#  - our {sendkey} is scx-12345-AbCdEf
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   schan://scx-12345-AbCdEf
```
