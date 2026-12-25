---
title: "Amonit Notifications"
description: "Trigger and resolve Amonit alerts through a Webhook integration."
sidebar:
  label: "Amonit"

source: https://amonit.dev

schemas:
  - amonit

has_incident: true

body_formats:
  - text

limits:
  max_chars: 1000

sample_urls:
  - amonit://{token}@{instance}
  - amonit://{token}@{instance}?priority=P1
  - amonit://{token}@{instance}?alias={key}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[Amonit](https://amonit.dev) is an on-call and alerting service. It receives Apprise notifications as alerts, which then page whoever is on-call.

1. Sign in to your instance at `https://{instance}.amonit.dev` and open **Integrations**.
2. Create a new integration and pick the **Webhook** type.
3. Copy the webhook URL. It looks like `https://{instance}.amonit.dev/api/v1/integrations/{token}/events`.

You can paste that URL into Apprise as-is, or take the instance and the token from it to build an `amonit://` URL.

## Syntax

Valid syntax is as follows:

- `amonit://{token}@{instance}`
- `amonit://{token}@{instance}?priority=P1`
- `amonit://{token}@{instance}?alias={key}`
- `https://{instance}.amonit.dev/api/v1/integrations/{token}/events`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                                                |
| -------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token    | Yes      | The token of your Webhook integration.                                                                                                                                                                                     |
| instance | Yes      | The name of your Amonit instance. This is the first part of `{instance}.amonit.dev`, not the full host name.                                                                                                               |
| priority | No       | The alert priority, from **P1** (highest) to **P5**. A plain number such as `2` also works. When it is not set, Amonit uses **P3**.                                                                                        |
| alias    | No       | A key of up to 255 characters that ties notifications to one alert. While an alert with this alias is open, new notifications are added to it instead of triggering another one, and a `success` notification resolves it. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Resolving Alerts

A `success` notification resolves an alert. Every other notification type (`info`, `warning` and `failure`) triggers one.

Set `alias` if you want your alerts to be resolved. Without it, Amonit can only resolve an open alert that has exactly the same message, and Apprise logs a warning. Use a different alias for each problem you monitor, so that one recovery does not resolve an unrelated alert.

## Message Length

An Amonit message can be up to 1,000 characters. Apprise places the title above the body, since an alert has no separate title field. A longer message is sent as is by default, and Amonit may refuse it. Add `?overflow=truncate` to your URL to cut it to 1,000 characters, so the alert is still sent.

## Examples

Trigger an alert:

```bash
apprise -vv -t "Database down" -b "The primary database is not responding" \
   "amonit://4f7Kq2ZtXbN8sVw3@acme?priority=P1"
```

Trigger an alert, then resolve it later by sending a `success` notification with the same alias:

```bash
apprise -vv -n failure -t "Disk almost full" -b "db01 is at 95% disk usage" \
   "amonit://4f7Kq2ZtXbN8sVw3@acme?alias=db01-disk"

apprise -vv -n success -t "Disk back to normal" -b "db01 is at 60% disk usage" \
   "amonit://4f7Kq2ZtXbN8sVw3@acme?alias=db01-disk"
```
