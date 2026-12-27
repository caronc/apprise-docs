---
title: "Data Overflow"
description: "Use the overflow URL option to split long messages into several notifications, truncate them to fit, send them as a file, or let the service enforce its own length limit."
sidebar:
  order: 10
---

## Introduction

Apprise normally sends your full message and title. Some services limit their
length. When known, these limits appear on the relevant
[service page](../../services/).

Use the **overflow** parameter when you want Apprise to handle these limits for you. Add it to your Apprise URL, for example:

- `schema://path/?overflow=attach`
- `schema://path/?overflow=split`
- `schema://path/?overflow=truncate`
- `schema://path/?overflow=upstream`
- `schema://path/?other=options&more=settings&overflow=split`

Choose one of these values:

| Variable     | Description                                                                                                                                                      |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **attach**   | Sends text that is too long as a file. Shorter text is sent as usual. See [Sending Long Text as a File](#sending-long-text-as-a-file).                           |
| **split**    | Preserves the full message by dividing it into as many notifications as needed. Each chunk is sized for the plugin's documented service limit and sent in order. |
| **truncate** | Sends one notification containing only the beginning that fits within the plugin's documented service limit. The remaining content is discarded.                 |
| **upstream** | Passes the full body to the service and lets it enforce its own limit. This is the default for most services.                                                    |

:::caution
Message limits vary between services, so this is a best-effort safeguard:

- Apprise tries to split between words.
- Formatting may change slightly when a message is split.
- A service may still reject a piece that is close to a strict limit.
- `split` can turn one large body into many notifications. Be especially careful with SMS or mobile services, where every message may count toward your plan or appear on your phone bill. Use `truncate` when losing the end is safer than sending many messages.

:::

## Sending Long Text as a File

Use `overflow=attach` with services that accept attachments, such as ntfy, Telegram or email:

```bash
apprise -vv -t "Nightly Backup" -b "$(cat backup.log)" \
   "ntfy://ntfy.sh/mytopic?overflow=attach"
```

When the text is too long for the service:

- The title is still sent as the title.
- The text becomes a file named after the date and time, such as `20261225143005-message.txt`. It ends in `.txt`, `.html` or `.md`, matching the format the service receives.
- To keep Markdown as it is, add `format=markdown` to the URL and use `--input-format=markdown`. Text with no declared format becomes a `.txt` file.
- Your own attachments are sent too.

:::note
Some services do not accept attachments, or only accept images or files in one of their modes. The text can't be delivered there, so Apprise reports that service as failed. Use `split` or `truncate` for those.
:::
