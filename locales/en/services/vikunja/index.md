---
title: "Vikunja Notifications"
description: "Turn notifications into Vikunja tasks with a priority, due date, reminders and labels, or add them as comments on an existing task."
sidebar:
  label: "Vikunja"

source: https://vikunja.io

schemas:
  - vikunja: insecure
  - vikunjas

has_attachments: true
has_selfhosted: true

body_formats:
  - html

sample_urls:
  - vikunjas://{token}/#{project}
  - vikunjas://{token}/{task}
  - vikunjas://{token}/#{project}/{task}
  - vikunja://{token}@{host}:{port}/#{project}
  - vikunjas://{token}@{host}/#{project}?priority=high&due=1d&remind=30m

limits:
  max_chars: 32768
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

:::note
Vikunja is a to-do list and task manager you can host yourself, or use through [Vikunja Cloud](https://vikunja.cloud). Each notification can go to one or more places: a project, where it becomes a new task, or an existing task, where it is added as a comment (or to the task's description, if you prefer).
:::

## Account Setup

1. Sign in to Vikunja and open **Settings** > **API Tokens**.
2. Create a new token. Give it a title and pick when it expires. Notifications stop working once it expires.
3. Under **Permissions**, click the **Task Management** preset. It ticks everything Apprise needs except one: if you use `?assignees=`, also tick **Projects** > **Projectusers**.

   If you would rather give the token only what you use, leave the preset alone and tick just these instead:

   | Section           | Tick             | Needed for                                           |
   | ----------------- | ---------------- | ---------------------------------------------------- |
   | Tasks             | Create           | Creating a new task in a project                     |
   | Projects          | Read All         | Finding a project by its name                        |
   | Tasks Comments    | Create           | Commenting on an existing task                       |
   | Tasks             | Read One, Update | `?update=` set to `append`, `timestamp` or `replace` |
   | Labels            | Read All, Create | `?labels=`                                           |
   | Tasks Labels      | Update Bulk      | `?labels=`                                           |
   | Projects          | Projectusers     | `?assignees=`                                        |
   | Tasks Assignees   | Update Bulk      | `?assignees=`                                        |
   | Tasks Attachments | Create           | Sending attachments                                  |

4. Click **Create Token** and copy the token. It starts with `tk_` and is your `{token}`.

You also need to know where each notification goes:

- A **project** is written with a `#` in front, followed by its name, such as `#Home Chores` (upper and lower case do not matter), or by its ID, such as `#5`. The ID is the number at the end of the project's web address. For `https://vikunja.example.com/projects/5`, it is `5`.
- A **task** is written as its ID alone, such as `42`. The ID is the number at the end of the task's web address. For `https://vikunja.example.com/tasks/42`, it is `42`. Do not use the `#12` number shown next to a task in its list; that only counts tasks inside one project.

## Syntax

Valid syntax is as follows:

### Vikunja Cloud

- `vikunjas://{token}/#{project}`
- `vikunjas://{token}/{task}`
- `vikunjas://{token}/#{project}/{task}`

### Your Own Server

- `vikunja://{token}@{host}/#{project}`
- `vikunja://{token}@{host}:{port}/#{project}`
- `vikunjas://{token}@{host}/#{project}`
- `vikunjas://{token}@{host}/{task}`
- `vikunjas://{token}@{host}/#{project}/{task}`

Use `vikunjas://` when your server is reached over `https://`, such as behind a reverse proxy. Vikunja Cloud is always reached over `https://`.

Options can be added to any of these, such as `?priority={priority}&due={due}&remind={remind}&labels={labels}`.

### Options Only

Every part can also be given as an option instead, which is handy when building the URL from a template or a YAML file:

- `vikunjas://?token={token}&to={targets}`
- `vikunjas://?token={token}&host={host}&port={port}&to={targets}`

## Parameter Breakdown

| Variable  | Required | Description                                                                                                                                                                                                                                                                                                                                                     |
| --------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| token     | Yes      | Your Vikunja API token. It can also be given with `?token=`.                                                                                                                                                                                                                                                                                                    |
| host      | \*No     | The hostname or IP address of your own Vikunja server. Leave it out to use Vikunja Cloud. It can also be given with `?host=`.                                                                                                                                                                                                                                   |
| port      | No       | The port your Vikunja server listens on, if it is not the usual one. It can also be given with `?port=`.                                                                                                                                                                                                                                                        |
| project   | \*No     | A project to create a new task in, by name or ID, with a `#` in front (`#Home` or `#5`). The `#` is optional for a name.                                                                                                                                                                                                                                        |
| task      | \*No     | The ID of an existing task to update, written as a number alone (`42`). See `update` for what it does to the task.                                                                                                                                                                                                                                              |
| to        | No       | More projects and tasks, separated by a comma (`?to=%23Home,42`). This is the same as adding them to the path.                                                                                                                                                                                                                                                  |
| mode      | No       | `cloud` for Vikunja Cloud or `private` for your own server. It is worked out from the URL, so you rarely need it.                                                                                                                                                                                                                                               |
| update    | No       | What a notification does to an existing task: `comment` (the default), `append`, `timestamp` or `replace`. See [Updating an Existing Task](#updating-an-existing-task). The first letter is enough, such as `update=t`.                                                                                                                                         |
| priority  | No       | The priority of new tasks, such as `low` or `urgent`. See [Priorities](#priorities). If not set, it follows the message type.                                                                                                                                                                                                                                   |
| due       | No       | Makes new tasks due this long from now, such as `30m`, `2h`, `1d` or `1w`. A number on its own is in minutes.                                                                                                                                                                                                                                                   |
| remind    | No       | Adds a reminder to new tasks this long from now, written the same way as `due`. Separate several with a comma (`30m,1d`). Each must be at least `1m` away.                                                                                                                                                                                                      |
| labels    | No       | Labels to add to new tasks, by name, separated by a comma. A label that does not exist yet is created.                                                                                                                                                                                                                                                          |
| assignees | No       | Users to assign new tasks to, by username, full name or email, separated by a comma. Case does not matter (except in an email, which Vikunja only confirms when written exactly as on the account) and a `@` in front is optional. A number nobody goes by is used as a user ID. Each user must be able to see the project. It can also be given as `?assign=`. |
| color     | No       | Colors new tasks to match the message type. The default is `yes`.                                                                                                                                                                                                                                                                                               |

\*At least one `project` or `task` must be given. Separate several with a `/`, such as `/#Home/42/#5`. A `host` is needed for your own server.

Project and label names, and the list of people who can see each project, are looked up once and then remembered for 6 hours, so later notifications go straight to them. If a user to assign is not found, that list is fetched again on the next notification, so someone who was just given access is picked up right away.

If the token is not allowed to look something up (for example, **Projects: Read All** is not ticked), Apprise remembers that for 6 hours and does not ask again until then. This is only mentioned in the debug output (`-vvv`). In the meantime:

- A project given by its ID, such as `#5`, still works. A project given by name cannot be found, so it does not get the notification.
- Labels and users that cannot be looked up are left off the new task. A user given by number is still sent along, for Vikunja to accept or refuse.

If a task does not exist, or a project or a user to assign cannot be found, the notification fails for that project or task. The others still receive it.

Reminders are sent by Vikunja itself, through whatever you have turned on under **Settings** > **General**, such as email reminders.

Attachments are uploaded to each task, whether it is new or existing.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Priorities

| priority               | Vikunja shows | Used by default for |
| ---------------------- | ------------- | ------------------- |
| `low` or `1`           | Low           | info, success       |
| `medium` or `2`        | Medium        |                     |
| `high` or `3`          | High          | warning             |
| `urgent` or `4`        | Urgent        | failure             |
| `do now`, `now` or `5` | DO NOW        |                     |

## Due Dates and Reminders

`due` and `remind` are counted from the moment the notification is sent. Write a number followed by a unit: `s` (seconds), `m` (minutes), `h` (hours), `d` (days) or `w` (weeks). There is no month or year unit, so use days or weeks instead. The number can be up to `9999`.

| When                | Write                |
| ------------------- | -------------------- |
| 30 minutes from now | `30m` (or just `30`) |
| 2 hours from now    | `2h`                 |
| This time tomorrow  | `1d`                 |
| Next week           | `1w` (or `7d`)       |
| In two weeks        | `2w`                 |
| Next month          | `30d` (or `4w`)      |
| Next year           | `52w` (or `365d`)    |

For example, a task due next week that reminds you tomorrow and again the day before it is due:

```bash
apprise -vv -t "Renew the domain" -b "The domain expires soon." \
    "vikunjas://tk_abc123/#Home?due=1w&remind=1d,6d"
```

## Updating an Existing Task

| update              | Task `42` gets                                  |
| ------------------- | ----------------------------------------------- |
| `comment` (default) | A new comment                                   |
| `append`            | The message added to the end of its description |
| `timestamp`         | The same, with the date and time above it       |
| `replace`           | The message as its new title and description    |

A project always gets a new task, whatever `update` is set to. `append`, `timestamp` and `replace` also need **Tasks: Read One** and **Update** on the token.

## YAML Configuration

Every part of the URL can also be given as its own key:

```yaml
urls:
  - vikunjas://:
      - token: tk_abc123
        host: vikunja.example.com
        to:
          - "#Home Chores"
          - 42
        update: timestamp
        assign: Jane Doe
        due: 1d
```

Leave out `host` to use Vikunja Cloud.

## Examples

Create a task in your `Home Chores` project on Vikunja Cloud for each notification:

```bash
# Replace tk_abc123 with your API token
apprise -vv -t "Backup failed" -b "The nightly backup did not finish." \
    "vikunjas://tk_abc123/#Home%20Chores"
```

Create an urgent task in the project with ID `5` on your own server that is due tomorrow, with a reminder in 30 minutes, an `alerts` label, and assigned to the user `jane`:

```bash
apprise -vv -t "Disk almost full" -b "Only 2% left on /data." \
    "vikunjas://tk_abc123@vikunja.example.com/#5?priority=urgent&due=1d&remind=30m&labels=alerts&assign=jane"
```

Add every notification as a comment on task `42`, with an attachment:

```bash
apprise -vv -b "Here is today's report." \
    --attach=/path/to/report.pdf \
    "vikunjas://tk_abc123@vikunja.example.com/42"
```

Create a task in both the `Home` and `Work` projects, and comment on task `42`, all from one notification:

```bash
apprise -vv -t "Power outage" -b "The UPS is running on battery." \
    "vikunjas://tk_abc123@vikunja.example.com/#Home/#Work/42"
```
