---
title: "Slack Notifications"
description: "Send messages to Slack channels and users through an incoming webhook, a bot token or Workflow Builder, with attachments, Markdown and Block Kit templates."
sidebar:
  label: "Slack"

source: https://slack.com/

schemas:
  - slack

has_chat: true
has_attachments: true
has_image: true

body_formats:
  - markdown: default
  - text

sample_urls:
  - https://hooks.slack.com/services/{tokenA}/{tokenB}/{tokenC}
  - slack://{tokenA}/{tokenB}/{tokenC}
  - slack://{OAuthToken}/
  - https://hooks.slack.com/workflows/{seg1}/{seg2}/{seg3}/{seg4}
  - slack://{seg1}/{seg2}/{seg3}/{seg4}/?mode=workflow
  - https://hooks.slack.com/triggers/{seg1}/{seg2}/{seg3}
  - slack://{seg1}/{seg2}/{seg3}/?mode=trigger

limits:
  - name: "Default"
    max_chars: 35000
  - name: "Block Kit (blocks=yes)"
    max_chars: 3000
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Message Format

Slack uses `markdown` by default for links, bold text, and simple lists. Set `?format=text` to send plain text instead.

Declaring your input format lets Apprise convert supported content before sending it. Without one, Apprise assumes the body is already suitable for the selected Slack format. `overflow=split` is then best effort, so use `overflow=upstream` when markup or structured content must remain intact.

## Account Setup

Slack is slightly more complicated than some of the other notification services, so here is a quick breakdown of what you need to know and do in order to send notifications through it using this tool:

### Method 1: Incoming Webhook

First off, Slack notifications require an _incoming-webhook_ it can connect to.

1. You can create this webhook from [here](https://my.slack.com/services/new/incoming-webhook/). Just follow the wizard to pre-determine the channel(s) you want your message to broadcast to.
2. Or you can create a Slack App [here](https://api.slack.com/slack-apps) and associate it with one of your Slack Workspaces. From here there are just a few extra steps needed to get your webhook URL (all done through the App's configuration screen):
   - You must **Activate** the **Incoming Webhook** _Feature_ if not already.
   - On this same configuration screen, you can create a webhook and assign it to a channel/user.

Regardless of what option you choose (above), both will result in giving you a webhook URL that looks something like this:<br/>
`https://hooks.slack.com/services/T1JJ3T3L2/A1BRTD4JD/TIiajkdnlazkcOXrIdevi7F`

This URL effectively equates to:<br/>
`https://hooks.slack.com/services/{tokenA}/{tokenB}/{tokenC}`

**Note:** Apprise supports this URL _as-is_ (_as of v0.7.7_); you no longer need to parse the URL any further. However there is slightly less overhead (internally) if you do.

If you want to convert this to an Apprise URL, do the following:
The last part of the URL you're given makes up the 3 tokens you need to send notifications with. It's very important to pay attention. In the above example the tokens are as follows:

1. **TokenA** is `T1JJ3T3L2`
1. **TokenB** is `A1BRTD4JD`
1. **TokenC** is `TIiajkdnlazkcOXrIdevi7F`

### Method 2: Create a Bot

Bots offer you slightly more flexibility than Webhooks do. The main difference is _Slack Bots_ can support attachments allowing you to leverage this in Apprise!

1. First create your [Slack App here](https://api.slack.com/apps?new_app=1).
1. Pick an App Name (such as _Apprise_) and select your workspace; click on **Create App**.
1. You'll be able to click on **Bots** menu selection from here where you can then choose to add a **Bot User**. Give it a name and then choose **Add Bot User**.
1. You'll need to provide the proper OAuth permissions:<br/>![Slack Bot OAuth Min Permissions](./images/285847dfb5ef03ee.png)
1. Now choose **Install App** to which you can choose **Install App to Workspace**.
1. You will need to authorize the app which you get prompted to do; so this step is easy.
1. Finally you'll get some very important information you will need for Apprise. From this point on you can either use the **OAuth Access Token** or the **Bot User OAuth Access Token** using the syntax `slack://{OAuth Access Token}`.

Your Apprise Slack URL (for accessing your Bot) might look something like:

- `slack://xoxp-1234-1234-1234-4ddbc191d40ee098cbaae6f3523ada2d`
- `slack://xoxb-1234-1234-4ddbc191d40ee098cbaae6f3523ada2d`

Both OAuth tokens you are provided have the ability to post text to channels and provide attachments. So it's up to you which of the two you choose to use.

## Syntax

Valid syntax is as follows:

- `slack://{tokenA}/{tokenB}/{tokenC}`
- `https://hooks.slack.com/services/{tokenA}/{tokenB}/{tokenC}`
- `slack://{OAuthToken}/`
  - A Bot has no default channel configurable through Slack like Webhooks do. If no channel is specified, then the channel `#general` is used.

Now if you're using the legacy webhook method (and not going through the App), you're granted a bit more freedom. As a result, the following URLs will also work for you through Apprise:

- `slack://{tokenA}/{tokenB}/{tokenC}/#{channel}`
- `slack://{tokenA}/{tokenB}/{tokenC}/#{channel1}/#{channel2}/#{channelN}`
- `slack://{OAuthToken}/#{channel}`
- `slack://{botname}@{OAuthToken}/#{channel1}/#{channel2}/#{channelN}`

If you know the _Encoded-ID_ of the channel you wish to access, you can use the plus (+) symbol to identify these separately from channels in the url. Valid syntax is as follows:

- `slack://{botname}@{tokenA}/{tokenB}/{tokenC}/+{encoded_id}`
- `slack://{botname}@{tokenA}/{tokenB}/{tokenC}/+{encoded_id1}/+{encoded_id2}/+{encoded_id3}`
- `slack://{botname}@{OAuthToken}/+{encoded_id}`
- `slack://{botname}@{OAuthToken}/+{encoded_id1}/+{encoded_id2}/+{encoded_id3}`

If you know the user_id you wish to transmit your slack notification to (instead of a channel), you can use the at symbol (@) to do this with. Valid syntax is as follows:

- `slack://{botname}@{tokenA}/{tokenB}/{tokenC}/@{user_id}`
- `slack://{botname}@{tokenA}/{tokenB}/{tokenC}/@{user_id1}/@{user_id2}/@{user_id3}`
- `slack://{botname}@{OAuthToken}/@{user_id}`
- `slack://{botname}@{OAuthToken}/@{user_id1}/@{user_id2}/@{user_id3}`

You can freely mix and match all of the combinations in any order as well:

- `slack://{botname}@{tokenA}/{tokenB}/{tokenC}/@{user_id}/#{channel}/+{encoded_id}`
- `slack://{botname}@{OAuthToken}/@{user_id}/#{channel}/+{encoded_id}`

### Method 3: Slack Workflow Builder Webhooks

[Slack Workflow Builder](https://slack.com/help/articles/360041352714) webhooks use a different URL format and are detected automatically. You can paste the native URL directly, or build an Apprise URL using `?mode=workflow` or `?mode=trigger`.

**Workflow Builder** (4-segment path under `/workflows/`):

- `https://hooks.slack.com/workflows/{seg1}/{seg2}/{seg3}/{seg4}`
- `slack://{seg1}/{seg2}/{seg3}/{seg4}/?mode=workflow`

**Workflow Trigger** (3-segment path under `/triggers/`):

- `https://hooks.slack.com/triggers/{seg1}/{seg2}/{seg3}`
- `slack://{seg1}/{seg2}/{seg3}/?mode=trigger`

Both forms post `{"text": "Title: Body"}` by default (title omitted when blank). You can also pass a `template=` file to send a custom Block Kit payload instead.

## Parameter Breakdown

| Variable   | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| tokenA     | Yes      | The first part of 3 tokens provided to you after creating an _incoming-webhook_. The OAuthToken is not required if using the Slack Webhook.                                                                                                                                                                                                                                                                                                                                              |
| tokenB     | Yes      | The second part of 3 tokens provided to you after creating an _incoming-webhook_. The OAuthToken is not required if using the Slack Webhook.                                                                                                                                                                                                                                                                                                                                             |
| tokenC     | Yes      | The last part of 3 tokens provided to you after creating an _incoming-webhook_. The OAuthToken is not required if using the Slack Webhook.                                                                                                                                                                                                                                                                                                                                               |
| OAuthToken | Yes      | The OAuth Token provided to you through the Slack App when using a _Bot_ instead of a Webhook. Token A, B and C are not used when using Bots.                                                                                                                                                                                                                                                                                                                                            |
| channel    | No       | Channels must be prefixed with a hash tag **#**! You can specify as many channels as you want by delimiting each of them by a forward slash (/) in the url.                                                                                                                                                                                                                                                                                                                              |
| encoded_id | No       | Slack allows you to represent channels and private channels by an _encoded_id_. If you know what they are, you can use this instead of the channel to send your notifications to. All encoded_id's must be prefixed with a plus symbol **+**!                                                                                                                                                                                                                                            |
| user_id    | No       | Users must be prefixed with an at symbol **@**! You can specify as many users as you want by delimiting each of them by a forward slash (/) in the url.                                                                                                                                                                                                                                                                                                                                  |
| botname    | No       | Optionally override the sender display name. In webhook mode, when no botname is set, Slack uses the display name configured in the webhook's own settings. Set this to have all notifications appear under a consistent custom name regardless of webhook configuration.                                                                                                                                                                                                                |
| footer     | No       | Identify whether or not you want the Apprise Footer icon to show with each message. By default this is set to **yes**.                                                                                                                                                                                                                                                                                                                                                                   |
| image      | No       | Identify whether or not you want the Apprise image (showing status color) to display with every message or not. By default this is set to **yes**.                                                                                                                                                                                                                                                                                                                                       |
| mode       | No       | Optionally enforce the mode the Slack plugin should operate in. This is detected by default, but possible options are `hook` (webhook mode), `gov-hook` (government webhook mode), `bot` (Slack Bot API), `workflow` (Workflow Builder webhook), and `trigger` (Workflow trigger webhook).                                                                                                                                                                                               |
| template   | No       | Path to a local template file. When set, the file's contents are used to build the Slack payload instead of the default layout (Block Kit mode is implied automatically). The template must be a JSON file whose top-level object contains a non-empty `"blocks"` list (Slack Block Kit format). Use `{{app_body}}`, `{{app_title}}`, `{{app_color}}`, `{{app_color_hex}}`, `{{app_type}}`, `{{app_id}}`, `{{app_desc}}`, `{{app_image_url}}`, and `{{app_url}}` as substitution tokens. |
| :token     | No       | Custom token(s) for template substitution. Prefix each token name with a colon in the URL (e.g. `?:mykey=myval`). Any token defined here is available as `{{mykey}}` inside the template file.                                                                                                                                                                                                                                                                                           |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Templating

The `?template=` argument lets you supply a pre-built Slack Block Kit JSON file. Apprise reads the file, substitutes any `{{token}}` placeholders, and posts the result directly -- giving you full control over the layout without modifying any Apprise code.

The template must be a valid JSON object with a non-empty `"blocks"` list (Slack Block Kit format). Block Kit is validated by the Slack API itself; an invalid structure will result in a rejected notification.

### Built-in Tokens

The following tokens are always available inside your template:

| Token           | Description                                                                 |
| --------------- | --------------------------------------------------------------------------- |
| `app_id`        | The application identifier; defaults to `Apprise`.                          |
| `app_desc`      | The application description; defaults to `Apprise Notification`.            |
| `app_color`     | A hex colour string for the message type (e.g. `#3AA3E3` for info).         |
| `app_color_hex` | Explicit alias for `app_color`; same hex string, self-documenting name.     |
| `app_type`      | The message type: `info`, `warning`, `success`, or `failure`.               |
| `app_title`     | The notification title passed via `--title` / `-t`.                         |
| `app_body`      | The notification body passed via `--body` / `-b`.                           |
| `app_image_url` | The image URL associated with the message type, if one exists.              |
| `app_url`       | The Apprise instance URL (defaults to `https://github.com/caronc/apprise`). |

### Custom Tokens

Any token you invent beyond the built-in set can be supplied at send time using the `:key=value` prefix on the Apprise URL:

```text
slack://{tokenA}/{tokenB}/{tokenC}/?template=/path/to/template.json&:env=production&:team=platform
```

Inside the template, reference it as `{{env}}` or `{{team}}`.

### Template Example

Save the following as a `.json` file and point `?template=` at it. This example produces a header block with the title, a section block with the body, and a coloured sidebar via the `color` field:

```json
{
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "{{app_title}}" }
    },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "{{app_body}}" }
    }
  ],
  "color": "{{app_color}}"
}
```

## Examples

Send a Slack notification to the channel `#nuxref`:

```bash
# Assuming our {tokenA} is T1JJ3T3L2
# Assuming our {tokenB} is A1BRTD4JD
# Assuming our {tokenC} is TIiajkdnlazkcOXrIdevi7F
# our channel nuxref is represented by #nuxref
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   slack:///T1JJ3T3L2/A1BRTD4JD/TIiajkdnlazkcOXrIdevi7F/#nuxref
```

Alternatively, if you're using the Bot, a Slack notification sent to the channel `#general` might look like this:

```bash
# Assuming our {OAuthToken} is xoxb-1234-1234-4ddbc191d40ee098cbaae6f3523ada2d
# our channel general is represented by #general
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   slack://xoxb-1234-1234-4ddbc191d40ee098cbaae6f3523ada2d/#general
```

If you want to disable the footer, you can do so like this:

```bash
# Assuming our {OAuthToken} is xoxb-1234-1234-4ddbc191d40ee098cbaae6f3523ada2d
# we want to send it to our #general channel; %23 is the encoded way of representing the #
# we set footer to no as well
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   slack://xoxb-1234-1234-4ddbc191d40ee098cbaae6f3523ada2d/%23general?footer=no
```

Send a notification using a custom Block Kit template (see the **Template Example** above), injecting custom tokens with the `:key=value` prefix:

```bash
# Assuming the template is saved at /etc/apprise/slack-blocks.json
apprise -vv -t "Deploy" -b "v2.3.1 deployed" \
   "slack://xoxb-1234-1234-4ddbc191d40ee098cbaae6f3523ada2d/%23ops/?template=/etc/apprise/slack-blocks.json&:env=production&:team=platform"
```
