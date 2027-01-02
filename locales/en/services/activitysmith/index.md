---
title: "ActivitySmith Notifications"
description: "Send Push Notifications to your iPhone and iPad with ActivitySmith, with channels, interruption levels, sounds, custom icons and links to open."
sidebar:
  label: "ActivitySmith"

source: https://activitysmith.com

schemas:
  - activitysmith

body_formats:
  - text

sample_urls:
  - activitysmith://{apikey}
  - activitysmith://{apikey}/{channel}
  - activitysmith://{apikey}/{channel1}/{channel2}/{channelN}

limits:
  - name: "Title"
    max_chars: 250
  - name: "Body"
    max_chars: 3072
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[ActivitySmith](https://activitysmith.com) sends Push Notifications to your iPhone and iPad. It is a paid service with a 7-day free trial.

1. Install [ActivitySmith from the App Store](https://apps.apple.com/us/app/activitysmith/id6752254835) and pair your device.
1. Open [API Keys](https://activitysmith.com/app/keys) and create a key.
1. Copy the key. It is shown only once.

## Syntax

Valid syntax is as follows:

- `activitysmith://{apikey}`
- `activitysmith://{apikey}/{channel}`
- `activitysmith://{apikey}/{channel1}/{channel2}/{channelN}`

Without a channel, every device the API key can reach is notified.

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                         |
| -------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Yes      | Your ActivitySmith API key. It can also be given as `?key=`.                                                                                                                                        |
| channel  | No       | The slug of a [channel](https://activitysmith.com/app/channels) to notify. A device in several of the channels is notified once. Channels can also be given as `?to=`, separated by commas.         |
| level    | No       | `passive` arrives quietly in the notification list, `active` is normal delivery, and `time-sensitive` can break through a Focus when you allow it in iOS. The default is `active`.                  |
| sound    | No       | The name of a [sound](https://activitysmith.com/docs/api-reference/endpoint/push-notification) in the app, such as `chime`, or `none`. The sound picked on the device is used when this is not set. |
| click    | No       | The link opened when you tap the notification. This can be a web page or the URL of an installed app, such as `shortcuts://`.                                                                       |
| icon     | No       | The `https://` address of an image to show as the icon.                                                                                                                                             |
| image    | No       | Set to `yes` to show an icon for the Apprise notification type. An `icon` is used first when both are set. The default is `no`.                                                                     |
| xtags    | No       | One or more tags, separated by commas, to filter your notification history by.                                                                                                                      |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Message Length

Apple limits a notification to 4096 bytes. ActivitySmith shortens a longer message on the device and keeps up to 16 KB of it in the notification history. Add `?overflow=split` to receive the rest as more notifications instead.

## Examples

Send an ActivitySmith notification to all of your devices:

```bash
# Assuming our {apikey} is ask_k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Backup Done" -b "nas01, 4 minutes" \
   "activitysmith://ask_k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa"
```

Send a notification to the `ops` channel that can break through a Focus, with a link to open:

```bash
# Assuming our {apikey} is ask_k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa
apprise -vv -t "Backup Failed" -b "Disk full on nas01" -n failure \
   "activitysmith://ask_k3Yq7Rw9Tz4LmNpQ2sVbXc8DfGh5JkWa/ops?level=time-sensitive&click=https://example.com"
```
