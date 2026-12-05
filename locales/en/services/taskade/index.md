---
title: "Taskade Notifications"
description: "Turn notifications into new tasks in one or more Taskade projects, with the message body as the task's note."
sidebar:
  label: "Taskade"

source: https://www.taskade.com

schemas:
  - taskade

body_formats:
  - text

sample_urls:
  - taskade://{token}/{project_id}
  - taskade://{token}/{project_id1}/{project_id2}/{project_idN}
  - taskade://?token={token}&to={project_id}

limits:
  - name: "Title"
    max_chars: 2000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
Taskade is an AI-native workspace where Taskade Genesis turns one prompt into a live, hosted app with AI agents and automations. Each notification becomes a new task in one or more Taskade projects.
:::

## Account Setup

1. Sign in to Taskade and open [Settings > API](https://www.taskade.com/settings/api).
2. Create a personal access token and copy it. It starts with `tskdp_` and is shown only once. This is your `{token}`.
3. Find the ID of each project to send to. The Taskade REST API lists the projects you can reach, with their IDs:

   ```bash
   curl -H "Authorization: Bearer {token}" \
       https://www.taskade.com/api/v1/me/projects
   ```

The [Taskade API documentation](https://www.taskade.com/api/documentation/v1) describes the endpoints Apprise uses.

## How a Notification Becomes a Task

- The title becomes the task, and the body becomes the task's note.
- A message without a title uses the first line of its body as the task, and the other lines as the note. A message of one line creates a task with no note.
- A Taskade note is one line of text, so the lines of the note are joined with a space. Empty lines are left out.
- A task can hold up to 2000 characters. Any text past that point goes to the start of the note, so nothing is lost.
- Each project gets one task. A project that is given twice still gets only one.
- The message type (info, success, warning or failure) does not change the task.

## Syntax

Valid syntax is as follows:

- `taskade://{token}/{project_id}`
- `taskade://{token}/{project_id1}/{project_id2}/{project_idN}`
- `taskade://{project_id}?token={token}`
- `taskade://?token={token}&to={project_id}`

## Parameter Breakdown

| Variable   | Required | Description                                                                                                                       |
| ---------- | -------- | --------------------------------------------------------------------------------------------------------------------------------- |
| token      | Yes      | Your Taskade personal access token. It can also be given with `?token=`.                                                          |
| project_id | Yes      | The ID of a project to create the task in. Separate several with a `/`. A project ID that is not valid is dropped with a warning. |
| to         | No       | More project IDs, separated by a comma. This is the same as adding them to the path.                                              |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Create a task with a note in one project:

```bash
# Replace tskdp_abc123 with your personal access token
# Replace yourProjectId with the ID of your project
apprise -vv -t "Backup failed" -b "The nightly backup did not finish." \
    "taskade://tskdp_abc123/yourProjectId"
```

Create the same task in two projects:

```bash
apprise -vv -b "Server rebooted" \
    "taskade://tskdp_abc123/projectId1/projectId2"
```

Use a YAML configuration file:

```yaml
urls:
  - taskade://:
      token: tskdp_abc123
      to: projectId1, projectId2
```
