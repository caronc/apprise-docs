---
title: "SupaBird Notifications"
description: "Save notifications as social media drafts in SupaBird, or schedule them into your next free posting slot."
sidebar:
  label: "SupaBird"

source: https://supabird.io

group: social

schemas:
  - supabird

body_formats:
  - text

sample_urls:
  - supabird://{apikey}
  - supabird://{apikey}/{social_set}

limits:
  max_chars: 25000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

[SupaBird](https://supabird.io) is a social media scheduler. Apprise saves each notification as a **draft** in your SupaBird account, so you can review and edit it there before it goes anywhere. Nothing is published.

This is useful for things you may want to post about, such as a new release, a new blog entry or a milestone.

:::note
SupaBird is a **paid** app with a free trial; there is no free plan.
:::

## Account Setup

1. Sign in to [SupaBird](https://x.supabird.io).
1. Open **Profile → API & Apps** and create an API key. The key starts with `sb_live_` and is shown only once. This is your `{apikey}`.

:::caution
Anyone who has your API key can post as you. Keep it private. You can revoke it in **Profile → API & Apps**.
:::

## Syntax

Valid syntax is as follows:

- `supabird://{apikey}`
- `supabird://{apikey}/{social_set}`
- `supabird://{apikey}?networks={network1},{network2}`
- `supabird://{apikey}?schedule=next_slot`

## Parameter Breakdown

| Variable   | Required | Description                                                                                                                                                       |
| ---------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| apikey     | Yes      | Your SupaBird API key. It can also be given with `?key=` or `?apikey=`.                                                                                           |
| social_set | No       | The social set (brand) to use: its name, id or one of its handles. It can also be given with `?set=`. Write spaces as `%20`.                                      |
| networks   | No       | Comma separated list of where the post goes: `x`, `linkedin`, `threads`, `bluesky` and `facebook` (Pages). SupaBird uses X only when none are given.              |
| schedule   | No       | `off` (default) saves a draft. `next_slot` schedules the notification into your next free posting slot, and SupaBird **publishes it automatically** at that time. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Social Sets

Most accounts have one social set, and you do not need to name it. SupaBird ignores the name in that case.

If your account has several sets, a draft goes into your default set unless you name one. Scheduling requires you to name one; without it SupaBird refuses the request and Apprise lists your sets in the log.

## Scheduling

Apprise only schedules when your URL says `?schedule=next_slot`. There is no option to publish immediately.

Each notification takes one slot, so avoid this option for alerts that repeat often. It needs posting slots set up in SupaBird with a free one in the next 8 days; otherwise the notification is reported as failed.

Instagram and TikTok are not listed under `networks`, since they need a picture or video and Apprise sends text only here.

## Limits

- A notification can be up to 25,000 characters. Apprise places the title above the body, since SupaBird has no separate title field. Each network has its own, shorter limits: a draft is saved anyway, and Apprise logs any warning SupaBird returns. When scheduling, a post that X can not take is refused.
- SupaBird allows 60 requests a minute per API key, of which 20 may be writes. Apprise paces itself to one notification every 3 seconds per URL. If SupaBird answers `429` and asks for a wait of 30 seconds or less, Apprise waits and tries once more.

If a connection drops while sending, check your drafts before sending the notification again, since SupaBird may already have received it.

## Examples

Save a notification as a draft:

```bash
# Replace sb_live_yourkey with your API key
apprise -vv -t "Version 2.0 is out" -b "Dark mode and faster exports." \
    "supabird://sb_live_yourkey"
```

Save a draft for X and LinkedIn in the social set called "My Brand":

```bash
apprise -vv -b "We just passed 1,000 users." \
    "supabird://sb_live_yourkey/My%20Brand?networks=x,linkedin"
```

Schedule into your next free posting slot (this gets published):

```bash
apprise -vv -b "A new article is on the blog." \
    "supabird://sb_live_yourkey?schedule=next_slot"
```

Use a YAML configuration file:

```yaml
urls:
  - supabird://sb_live_yourkey:
      tag: social
```
