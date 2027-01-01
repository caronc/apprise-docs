---
title: "Notily Notifications"
description: "Send text notifications to a selected Notily receiving endpoint or Topic."
sidebar:
  label: "Notily"

source: https://www.notily.app/

schemas:
  - notily

body_formats:
  - text

sample_urls:
  - notily://{token}/{endpoint_id}
  - notily://{token}/topic:{topic_id}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[Notily](https://www.notily.app/) is a hosted messaging service that routes
notifications to receiving devices, verified email endpoints, webhooks, and
Topics. Apprise can send a title and body using a Notily API Endpoint token.

## Account Setup

1. Sign in to the Notily Console. Set up a receiving endpoint
   (for example, a connected web or CLI endpoint), or a Topic with
   receiving endpoints subscribed to it.
2. Under **Endpoints**, choose **Add endpoint**, then **API**. Generate an
   API token, choose when it expires, copy the token, and save the endpoint.
3. Copy the UUID of your receiving endpoint or Topic. An API endpoint is
   send-only, so do not use the sender endpoint as your destination.

See the [API setup guide](https://docs.notily.app/endpoints/api) for
details. The token is shown only once. Keep it and any configured Apprise
URLs containing it private.

## Syntax

- `notily://{token}/{endpoint_id}`
- `notily://{token}/topic:{topic_id}`

Choose exactly one destination for each Apprise URL. Use a Topic to route one
message to multiple subscribed receiving endpoints.

## Parameter Breakdown

| Variable    | Required | Description                                                                  |
| ----------- | -------- | ---------------------------------------------------------------------------- |
| token       | Yes      | The Notily API Endpoint token, beginning with `notily_api_`.                 |
| endpoint_id | Yes      | The UUID of a receiving endpoint (omit when routing to a Topic instead).     |
| topic_id    | Yes      | The UUID of a Topic, preceded by `topic:` (omit when targeting an endpoint). |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a notification to a receiving endpoint:

```bash
apprise -t "Backup completed" -b "The backup finished successfully." \
  "notily://API_TOKEN/11111111-1111-4111-8111-111111111111"
```

Or send an alert to a Topic:

```bash
apprise -t "Build failed" -b "Check the build logs." \
  "notily://API_TOKEN/topic:22222222-2222-4222-8222-222222222222"
```

Replace the placeholder token and UUID with your own values. Use a protected
Apprise configuration file rather than storing the token in a shared script.

## Limits and Delivery

- Title: up to 200 characters.
- Body: up to 1000 characters.
- This integration sends text only and does not support attachments.
- Notily API Endpoint sends are server-readable, not device-to-device
  end-to-end encrypted.
- A successful result means Notily accepted dispatch, not that every
  receiving device acknowledged the message. A partial or entirely failed
  dispatch is reported as a failure.
- If a request times out, check the delivery history before resending. Apprise
  retries within one notification reuse its idempotency key. Notily retains
  the original result for 24 hours. Explicit delivery failures require
  inspection; do not repeat every recipient because a Topic was partially
  accepted.

Review the [Send API](https://docs.notily.app/developer/send-api) and
[Delivery Details](https://docs.notily.app/messaging/delivery) documentation
for the service's delivery semantics and limits.
