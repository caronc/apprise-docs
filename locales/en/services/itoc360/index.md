---
title: "ITOC360 Notifications"
description: "Trigger and resolve ITOC360 alerts through an alert source token, with severities and deduplication keys."
sidebar:
  label: "ITOC360"

source: https://www.itoc360.com

schemas:
  - itoc360

has_incident: true

sample_urls:
  - itoc360://{token}
  - itoc360://{token}?severity={severity}
  - itoc360://{token}?action=resolve&dedup={key}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[ITOC360](https://www.itoc360.com) is an on-call and incident management platform. It receives Apprise notifications as alerts, which then page whoever is on-call.

1. Log in to ITOC360 and open **Management** → **Alert sources**.
2. Click **Create source** and select **Zapier** from the list. Apprise sends the same events this source type accepts; you do not need a Zapier account.
3. Open the detail page of the new source and copy its **token**.

The [ITOC360 documentation](https://docs.itoc360.com/integrations/inbound-integrations/workflow-and-automation/zapier-integration) describes the source and the events it accepts. If you already have the webhook URL found there, you can also paste it into Apprise as-is.

## Syntax

Valid syntax is as follows:

- `itoc360://{token}`
- `itoc360://{token}?severity={severity}`
- `itoc360://{token}?action=resolve&dedup={key}`
- `https://api.itoc360.app/functions/v1/events?token={token}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                                                                                                                                                                         |
| -------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Yes      | The token of your ITOC360 alert source.                                                                                                                                                                                                                                                                                                             |
| action   | No       | What to do with the alert. Possible values are **map**, **trigger** and **resolve**. **map** resolves the alert when the notification type is `success` and triggers one for every other type. **trigger** triggers a new alert every time, even when the title repeats, and **resolve** always resolves it. The default is **map**.                |
| severity | No       | The alert severity. Possible values are **critical**, **high**, **medium** and **low**. When it is not set, the notification type decides it: `failure` is sent as **critical**, `warning` as **medium**, and both `info` and `success` as **low**.                                                                                                 |
| dedup    | No       | The deduplication ID ITOC360 uses to tie notifications to one alert. Without it, **map** and **resolve** use an ID made from the title (or the first line of the message when there is no title), so a `success` notification resolves the alert that a `failure` with the same title triggered, while **trigger** triggers a new alert every time. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Trigger an alert:

```bash
apprise -vv -n failure -t "Database down" -b "The primary database is not responding" \
   "itoc360://token"
```

Trigger an alert, then resolve it later by sending a `success` notification with the same title:

```bash
apprise -vv -n failure -t "Disk almost full" -b "db01 is at 95% disk usage" \
   "itoc360://token?severity=high"

apprise -vv -n success -t "Disk almost full" -b "db01 is back to normal" \
   "itoc360://token"
```

Always resolve the alert with a fixed deduplication ID, whatever the notification type:

```bash
apprise -vv -t "Disk" -b "db01 is back to normal" \
   "itoc360://token?action=resolve&dedup=db01-disk"
```

When you do not give a title, the first line of your message is used as the alert title.
