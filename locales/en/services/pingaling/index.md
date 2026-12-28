---
title: "pingaling Notifications"
description: "Send push notifications to the pingaling app on your iPhone or iPad, through a watcher you run yourself."
sidebar:
  label: "pingaling"

source: https://www.threeluckystars.com/pingaling

schemas:
  - pingaling

has_selfhosted: true

body_formats:
  - text

sample_urls:
  - pingaling://{host}/{token}
  - pingaling://{host}:{port}/{token}

limits:
  - name: "Title"
    max_chars: 80
  - name: "Body"
    max_chars: 400
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

pingaling is an iPhone and iPad app that watches your network and pings you when things go down. There is no account and no central API: the app sets up a small watcher that you run yourself on Cloudflare, Fly.io or Docker, and Apprise posts to that watcher.

1. Install [pingaling](https://www.threeluckystars.com/pingaling) and set up your watcher. Incoming alerts need pingaling Pro, a one-time purchase.
1. In the app, open **Settings** > **Incoming alerts** and add a link.
1. Copy the link. It looks like `https://{host}/in/{token}`. Treat it like a password.

## Syntax

Valid syntax is as follows:

- `pingaling://{host}/{token}`
- `pingaling://{host}:{port}/{token}`

You can also change `https://` to `pingaling://` in the link you copied:

- `pingaling://{host}/in/{token}`

A watcher on Docker answers only inside your tailnet, so Apprise has to run on a device in the same tailnet.

## Parameter Breakdown

| Variable | Required | Description                                                                           |
| -------- | -------- | ------------------------------------------------------------------------------------- |
| host     | Yes      | Your watcher's address.                                                               |
| port     | No       | Your watcher's port, if it isn't 443.                                                 |
| token    | Yes      | The last part of your link: 24 letters and numbers, upper and lower case both matter. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Notification Types

| Apprise type                 | In pingaling                     |
| ---------------------------- | -------------------------------- |
| `success`                    | Delivered quietly, as good news. |
| `info`, `warning`, `failure` | Delivered as an alert.           |

`info` is what Apprise uses when no type is given, so it is sent as an alert too.

## Limits

One link takes up to 10 notifications an hour. All of a watcher's links together take up to 20 an hour and 50 a day. After that, the watcher refuses the notification and Apprise reports that it failed.

A message keeps its first 4 lines. Emoji are removed, because pingaling adds its own.

## Examples

Send a pingaling notification:

```bash
# Assuming our {host} is pingaling.example.workers.dev
# Assuming our {token} is aB3dE6gH9jK2mN5pQ8sT1vW4
apprise -vv -n failure -t "Backup failed" -b "Disk full on nas-garage" \
   pingaling://pingaling.example.workers.dev/aB3dE6gH9jK2mN5pQ8sT1vW4
```

Use the link from the app with `https://` changed to `pingaling://`, here for a watcher on Docker:

```bash
# Assuming our {host} is pingaling.example.ts.net
# Assuming our {token} is aB3dE6gH9jK2mN5pQ8sT1vW4
apprise -vv -n success -t "Backup finished" -b "42 GB in 12 minutes" \
   pingaling://pingaling.example.ts.net/in/aB3dE6gH9jK2mN5pQ8sT1vW4
```
