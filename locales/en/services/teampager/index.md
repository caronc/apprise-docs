---
title: "TeamPager Notifications"
description: "Open and resolve TeamPager pages through its incoming webhook."
sidebar:
  label: "TeamPager"

source: https://www.teampager.io

schemas:
  - teampager

has_incident: true

body_formats:
  - text

sample_urls:
  - teampager://{org_id}/{secret}
  - teampager://{org_id}/{secret}/{board}
  - teampager://{org_id}/{secret}?action=resolve&dedup={key}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

[TeamPager](https://www.teampager.io) is an on-call pager. Each Apprise notification opens a page: TeamPager calls, texts or emails whoever is on call, and moves to the next person if nobody acknowledges.

You need to be an owner of the organization:

1. Sign in to TeamPager and open **Organization**. Your organization ID is shown under **Overview**.
2. Under **Integrations**, find **Webhook secret** and click **Show once**. The secret starts with `tpwh_`.
3. To page a specific board instead of the default one, copy the board ID from the address **Integrations** shows for that board (the value after `scheduleId=`).

## Syntax

Valid syntax is as follows:

- `teampager://{org_id}/{secret}`
- `teampager://{org_id}/{secret}/{board}`
- `teampager://{org_id}/{secret}?action=resolve&dedup={key}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                |
| -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| org_id   | Yes      | Your TeamPager organization ID.                                                                                                                                                                                                                                                                                                                                                                            |
| secret   | Yes      | Your organization's webhook secret. It starts with `tpwh_`.                                                                                                                                                                                                                                                                                                                                                |
| board    | No       | The board to page. Without it, TeamPager uses your default board.                                                                                                                                                                                                                                                                                                                                          |
| action   | No       | What to do with the page. Possible values are **map**, **trigger** and **resolve**. **map** resolves the page when the notification type is `success` and opens one for every other type. **trigger** opens a new page every time, even when the title repeats, and **resolve** always resolves it. The default is **map**.                                                                                |
| dedup    | No       | The key TeamPager uses to tie notifications to one page. While a page is open, notifications with the same key do not open a second one. Without it, **map** and **resolve** use the title (or the first line of the message when there is no title) as the key, so a `success` notification resolves the page that a `failure` with the same title opened, while **trigger** opens a new page every time. |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Page whoever is on call:

```bash
apprise -vv -t "Database down" -b "The primary database is not responding" \
   "teampager://01KC8Z3M5QF7N2R4T6V8W0XY9Z/tpwh_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
```

Open a page, then resolve it later by sending a `success` notification with the same title:

```bash
apprise -vv -n failure -t "Disk almost full" -b "db01 is at 95% disk usage" \
   "teampager://01KC8Z3M5QF7N2R4T6V8W0XY9Z/tpwh_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"

apprise -vv -n success -t "Disk almost full" -b "db01 is back to normal" \
   "teampager://01KC8Z3M5QF7N2R4T6V8W0XY9Z/tpwh_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
```

Page a specific board:

```bash
apprise -vv -t "Payments API down" -b "5 errors in a row" \
   "teampager://01KC8Z3M5QF7N2R4T6V8W0XY9Z/tpwh_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef/97631489-168c-4292-bdc5-e0c13b0b0fa3"
```

When you do not give a title, the start of your message is used as the page title.

Your message is shown as the page's details. TeamPager shows up to 600 characters of it.
