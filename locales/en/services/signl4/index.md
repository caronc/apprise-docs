---
title: "SIGNL4 Notifications"
description: "Raise SIGNL4 alerts for your team with a team or integration secret, then resolve them later, with service, location and alerting options."
sidebar:
  label: "SIGNL4"

source: https://www.signl4.com

schemas:
  - signl4

has_incident: true

sample_urls:
  - signl4://{secret}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

You need to have an account with [SIGNL4](https://www.signl4.com) and use your SIGNL4 team or integration secret.

[SIGNL4](https://www.signl4.com) sends actionable mobile alerts to the responsible users or teams. It provides a powerful set of features including a mobile app, push notifications, SMS, voice calls, automated escalations, and duty scheduling. This ensures that critical alerts are delivered instantly and reliably to the right people – anytime, anywhere.

1. Visit [signl4.com](https://www.signl4.com/) and sign up if you do not already have an account.
2. Once logged in, get your SIGNL4 team or integration secret as described [here](https://support.signl4.com/hc/en-us/articles/360015827597-Where-is-my-team-secret).
3. Your SIGNL4 team or integration secret is the hostname in your Apprise URL.

## Syntax

Valid syntax is as follows:

- `signl4://{secret}`

## Parameter Breakdown

| Variable          | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| secret            | Yes      | The "secret" is your SIGNL4 team or integration secret.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| service           | No       | Assigns the alert to the service/system category with the specified name.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| location          | No       | Transmit location information ('latitude, longitude') with your event and display a map in the mobile app.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| alerting_scenario | No       | If this event triggers an alert, allows to control how SIGNL4 notifies the team. **single_ack**: Only one person needs to acknowledge this alert. **multi_ack**: The alert must be confirmed by the number of people who are on duty at the time this alert is created. **emergency**: All people in the team are notified regardless of their duty status and must acknowledge the alert, which is also assigned to the built-in emergency category.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| filtering         | No       | Specify a boolean value of true or false to apply event filtering for this event, or not. If set to true, the event will only trigger a notification to the team, if it contains at least one keyword from one of your services and system categories (i.e. it is whitelisted).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| external_id       | No       | If the event originates from a record in a 3rd party system, use this parameter to pass the unique ID of that record. That ID will be communicated in outbound webhook notifications from SIGNL4, which is great for correlation/synchronization of that record with the alert. `dedup` is an alias. When it is not set and `action` is anything other than `trigger`, the title (or the first line of the message when there is no title) is used as the ID, so a `success` notification resolves the alert that a `failure` with the same title raised.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| action            | No       | What to do with the alert. Possible values are **trigger**, **map**, **acknowledge** and **resolve**. **trigger** always raises a new alert. **map** resolves the alert when the notification type is `success` and raises one for every other type. **acknowledge** and **resolve** always acknowledge or resolve it. The default is **trigger**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| status            | No       | If you want to resolve an existing alert by an external id (external_id), you can add this status parameter. It has three possible values: **new**: Default value which means that this event triggers a new alert. **acknowledged**: If you want to acknowledge a previously triggered alert (e.g. someone responded in the 3rd party system and not in the mobile app during business hours), set the "status" to "acknowledged" and provide an external ID via the "external_id" parameter for the alert you want to acknowledge. It is only possible to acknowledge an alert with a provided external id that initially triggered it. **resolved**: If you want to resolve a previously triggered alert (e.g. monitoring system has auto-closed the event), make sure to set the X-S4-Status to 'resolved' and provide an external ID via the "external_id" parameter for the alert(s) you want to resolve. It is only possible to resolve a alert with a provided external id that initially triggered it. When set, it is sent as-is and takes priority over `action`. |

You can find more information [here](https://docs.signl4.com/integrations/webhook/webhook.html).

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Sends a simple SIGNL4 alert:

```bash
apprise -vv \
   --title 'Alert from Apprise' \
   --body 'Hello world.' \
   'signl4://secret'
```

Here is another example:

```bash
apprise -vv --title 'Alert from Apprise' \
  --body 'Hello world.' \
   'signl4://secret?service=IoT&location=52.3984235,13.0544149&external_id=a2&status=new'
```

Raise an alert on a `failure` and resolve it later by sending a `success` notification with the same title:

```bash
apprise -vv -n failure -t "Disk almost full" -b "sda is at 95%" \
   "signl4://secret?action=map"

apprise -vv -n success -t "Disk almost full" -b "sda is back to normal" \
   "signl4://secret?action=map"
```
