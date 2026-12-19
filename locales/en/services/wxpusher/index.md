---
title: "WxPusher Notifications"
description: "Send a personal notification with a Simple Push Token, or notify users and topics with an App Token."
sidebar:
  label: "WxPusher"

source: https://wxpusher.zjiecode.com/

schemas:
  - wxpusher

sample_urls:
  - wxpusher://{spt}
  - wxpusher://{app_token}/{userid}
  - wxpusher://{app_token}/{userid1}/{userid2}/{useridN}
  - wxpusher://{app_token}/{topic}
  - wxpusher://{app_token}/{topic1}/{topic2}/{topicN}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Personal Notifications

Use a Simple Push Token (SPT) to send a notification to yourself. You do not need an application or a user ID.

1. Open **Me → SPT** in the WxPusher client or follow the [Simple Push guide](https://wxpusher.zjiecode.com/docs/?utm_source=apprise#/?id=spt).
2. Copy the entire token, including the `SPT_` prefix, into your private Apprise configuration.
3. Send a test notification and check the inbox for the same account.

```text
wxpusher://SPT_example
```

The token already identifies the recipient. Do not add a user, topic, or `to=` parameter. Keep the URL private because anyone with the token can send you notifications.

## Application Notifications

1. Create an application in the [WxPusher console](https://wxpusher.zjiecode.com/admin/?utm_source=apprise).
2. Copy the App Token from the application settings.
3. Add at least one subscribed user ID or numeric topic ID after the token.

<img width="1428" alt="appToken" src="./images/1cfd1232081adc73.png"/>

## Syntax

- `wxpusher://{spt}`
- `wxpusher://{app_token}/{userid}`
- `wxpusher://{app_token}/{topic}`
- `wxpusher://{app_token}/{topic}/{userid}`

## Parameter Breakdown

| Variable  | Required         | Description                            |
| --------- | ---------------- | -------------------------------------- |
| spt       | Personal only    | Simple Push Token starting with `SPT_` |
| app_token | Application only | App Token starting with `AT_`          |
| userid    | User or topic    | User ID starting with `UID_`           |
| topic     | User or topic    | Numeric topic ID                       |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a WxPusher notification using a topic.

```bash
# Assuming our {app_token} is AT_12345
# Assuming our {topic} is 987
apprise -vv -t "Test Message Title" -b "Test Message Body" -n failure  \
   wxpusher://AT_12345/987
```

Here is an example of notifying a user:

```bash
# Assuming our {app_token} is AT_12345
# Assuming our {user} is UID_123
apprise -vv -t "Test Message Title" -b "Test Message Body" -n failure  \
   wxpusher://AT_12345/UID_123
```

We can notify a variety of users/topics by listing them in the path.

```bash
# Assuming our {app_token} is AT_12345
# Assuming our {user} is UID_123 and UID_456
# Assuming our {topic} is 5555 and 4444
apprise -vv -t "Test Message Title" -b "Test Message Body" -n failure  \
   wxpusher://AT_12345/UID_123/5555/4444/UID_456
```
