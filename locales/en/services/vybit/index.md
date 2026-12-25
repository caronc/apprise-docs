---
title: "Vybit Notifications"
description: "Trigger a custom notification sound and send a message with an optional image and tap destination."
sidebar:
  label: "Vybit"
source: https://www.vybit.net/how-it-works
schemas:
  - vybit
sample_urls:
  - vybit://{token}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Create a Vybit, choose a sound and turn it on.
2. Under **Trigger Settings**, choose **Webhook**. Leave **Run Once** off for recurring alerts.
3. Copy the **Trigger URI**. The last path component is the trigger key.
4. Check who subscribes to the Vybit before sending a test.

Anyone with the open Trigger URI can trigger the alert. Keep the URI and key private. This plugin uses the open webhook described in [How Vybit Works](https://www.vybit.net/how-it-works).

## Syntax

- `vybit://{token}`
- `https://vybit.net/trigger/{token}`

Use the first form to specify optional parameters. The Vybit you select determines the sound. Apprise combines the title and body in a single message.

## Parameter Breakdown

| Variable   | Required | Description                                                                                      |
| ---------- | -------- | ------------------------------------------------------------------------------------------------ |
| `token`    | Yes      | Trigger key for one Vybit.                                                                       |
| `click`    | No       | HTTPS page to open when the recipient taps the alert.                                            |
| `imageurl` | No       | Direct HTTPS link to a publicly accessible JPG, JPEG or PNG under 1 MB. Vybit fetches the image. |

URL-encode each nested URL. Only use links you are comfortable sharing with Vybit and the recipients. Omit either option to keep the corresponding default from the Vybit app.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Send a message using a saved Apprise configuration tagged `vybit`.

```bash
apprise --tag=vybit --title="Home IT" --body="Backup finished"
```

Example configuration line with a tap destination and an image. Replace the placeholder key and URLs before use.

```text
vybit = vybit://TRIGGER_KEY?click=https%3A%2F%2Fexample.org%2Fstatus&imageurl=https%3A%2F%2Fexample.org%2Ficon.png
```

## Troubleshooting

Vybit can return HTTP 200 even when it skips an alert. Apprise checks the response for a successful trigger result. If the Vybit is off, enable it in the app. If you have reached the monthly notification limit, check your plan before retrying.
