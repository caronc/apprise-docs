---
title: "brrr Notifications"
description: "Send push notifications through a shared or device-specific brrr webhook."
sidebar:
  label: "brrr"

source: https://brrr.now/

schemas:
  - brrr

body_formats:
  - text

sample_urls:
  - brrr://{token}
  - brrr://{token}?thread_id=backups&sound=upbeat_bells
  - https://api.brrr.now/v1/{token}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Install [brrr](https://apps.apple.com/us/app/brrr-send-push-notifications/id6755617665) and allow notifications.
2. Copy the webhook for one device or choose the shared webhook to reach all your registered devices.
3. Use the full webhook in Apprise, or copy the secret after `/v1/` into a `brrr://` URL to customize delivery.

:::caution
Anyone with the webhook can send alerts. Keep it private. Opening it in a browser can trigger a notification.
:::

## Syntax

- `https://api.brrr.now/v1/{token}`
- `brrr://{token}`
- `brrr://{token}?thread_id=backups&sound=upbeat_bells`

## Parameter Breakdown

| Variable           | Required | Description                                                                                                     |
| ------------------ | -------- | --------------------------------------------------------------------------------------------------------------- |
| token              | Yes      | Webhook secret, including the `br_` prefix.                                                                     |
| thread_id          | No       | Use the same identifier to group related alerts in Notification Center.                                         |
| sound              | No       | Choose `default`, `system`, or a [brrr sound](https://brrr.now/docs/) such as `upbeat_bells` on iPhone or iPad. |
| interruption_level | No       | Choose `passive`, `active`, `time-sensitive`, or `critical`. Omit for system defaults.                          |
| volume             | No       | Critical alerts only. Use a value from 0 to 1. Omit for full volume.                                            |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Replace `YOUR_SECRET` with the secret from the app. Use the same thread for both updates to group them together.

Send a silent progress update.

```bash
apprise -t "Backup" -b "Backup started" \
  "brrr://YOUR_SECRET?thread_id=backups&interruption_level=passive"
```

Request a sound when the backup completes.

```bash
apprise -t "Backup" -b "Backup complete" \
  "brrr://YOUR_SECRET?thread_id=backups&interruption_level=active&sound=upbeat_bells"
```

Device settings can silence active alerts. Time-sensitive alerts can interrupt Focus. Critical alerts require permission on the device. Apprise never selects a critical alert automatically.
