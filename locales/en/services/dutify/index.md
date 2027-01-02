---
title: "Dutify Notifications"
description: "Turn notifications into new tasks in one or more Dutify lists, with the message body as the task's description."
sidebar:
  label: "Dutify"

source: https://dutify.ai

schemas:
  - dutify

body_formats:
  - html

sample_urls:
  - dutify://{apikey}/{list_id}
  - dutify://{apikey}/{list_id1}/{list_id2}/{list_idN}
  - dutify://?apikey={apikey}&to={list_id}

limits:
  - name: "Title"
    max_chars: 500
  - name: "Body"
    max_chars: 50000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

1. Sign in to Dutify, open your workspace settings, then **API keys**.
2. Create a key with the `tasks:write` scope and copy it. It starts with `dk_live_`. This is your `{apikey}`.
3. Find the identifier of each list to send to. Open the list in Dutify: the last part of its address is the list identifier. For example, in `https://cloud.dutify.ai/manage/list/abcWorkspace/abcSpace/abcList123`, the identifier is `abcList123`.

The [Dutify API catalog](https://dutify.ai/mp/api/v1/api-catalog) describes the endpoint Apprise uses.

## How a Notification Becomes a Task

- The title becomes the task title, and the body becomes the task's description.
- A message without a title uses the first line of its body as the task title.
- Task descriptions are rich text, so the body is sent as HTML. Plain text and Markdown are converted first.
- A title can hold up to 500 characters.
- Each list gets one task. If a retry follows a failure, lists that already got the task are skipped.
- The message type (info, success, warning or failure) does not change the task.
- Attachments are not supported.

## Syntax

Valid syntax is as follows:

- `dutify://{apikey}/{list_id}`
- `dutify://{apikey}/{list_id1}/{list_id2}/{list_idN}`
- `dutify://{list_id}?apikey={apikey}`
- `dutify://?apikey={apikey}&to={list_id}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                         |
| -------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| apikey   | Yes      | Your Dutify API key. It can also be given with `?apikey=`.                                                                          |
| list_id  | Yes      | The identifier of a list to create the task in. Separate several with a `/`. A list ID that is not valid is dropped with a warning. |
| to       | No       | More list identifiers, separated by a comma. This is the same as adding them to the path.                                           |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Create a task with a description in one list:

```bash
# Replace dk_live_abc123 with your API key
# Replace yourListId with the identifier of your list
apprise -vv -t "Backup failed" -b "The nightly backup did not finish." \
    "dutify://dk_live_abc123/yourListId"
```

Create the same task in two lists:

```bash
apprise -vv -b "Server rebooted" \
    "dutify://dk_live_abc123/listId1/listId2"
```

Use a YAML configuration file:

```yaml
urls:
  - dutify://:
      apikey: dk_live_abc123
      to: listId1, listId2
```
