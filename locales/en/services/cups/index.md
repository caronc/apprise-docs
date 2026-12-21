---
title: "CUPS Printer Notifications"
description: "Print notifications on printers set up in CUPS, on this computer or a print server."
sidebar:
  label: "CUPS Printer"

source: https://openprinting.github.io/cups/

schemas:
  - cups: insecure
  - cupss

has_attachments: true
has_local: true
has_selfhosted: true

keywords: "Common UNIX Printing System"

body_formats:
  - text

sample_urls:
  - cups://{printer}
  - cups://{host}/{printer}
  - cupss://{user}:{password}@{host}:{port}/{printer}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

CUPS is the print system used by Linux, macOS and the BSDs. Apprise prints on any printer CUPS already knows, using the printer's name. To list the printers set up on a computer, run:

```bash
lpstat -p
```

Each notification is sent as text, and CUPS lays it out for the printer, using its paper size and fonts for many languages. Long messages carry on to more pages. Attachments, such as a PDF or a photo, are printed as they are, each as its own print job.

### Local Mode

Local mode prints on printers set up on the same computer as Apprise, such as `cups://HL-L8360CDW`. Apprise talks to CUPS directly, the same way the `lp` command does, so no port or login is needed.

### Remote Mode

Remote mode prints on printers shared by a CUPS server elsewhere on your network, such as `cups://printserver.lan/HL-L8360CDW`. The server must share its printers with other computers. On the server, run `cupsctl --share-printers`.

### Choosing the Mode

Apprise uses remote mode when the URL has any of the following, and local mode otherwise:

- a server name with a dot in it, an IP address, or `localhost`
- a port, a user or a password
- the `cupss://` schema

Use `?mode=local` or `?mode=remote` to choose it yourself, such as for a server name with no dot (`cups://printserver/office?mode=remote`).

:::note
Apprise Server turns this service off by default so that callers cannot print on your network. Remove `cups` from `APPRISE_DENY_SERVICES` to use it there.
:::

## Syntax

Valid syntax is as follows:

- `cups://{printer}`
- `cups://{printer1}/{printer2}/{printerN}`
- `cups://{host}/{printer}`
- `cups://{host}:{port}/{printer}`
- `cups://{user}@{host}/{printer}`
- `cups://{user}:{password}@{host}:{port}/{printer1}/{printer2}/{printerN}`
- `cupss://{host}/{printer}`
- `cupss://{host}:{port}/{printer}`
- `cupss://{user}@{host}/{printer}`
- `cupss://{user}:{password}@{host}:{port}/{printer1}/{printer2}/{printerN}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                        |
| -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| printer  | Yes      | The name of the printer, as `lpstat -p` shows it. Give more than one to print on each of them.                                     |
| host     | No       | The IP address or host name of the CUPS server. Leave it out to print on this computer.                                            |
| port     | No       | The port the CUPS server listens on. The default is **631** for both **cups://** and **cupss://**.                                 |
| user     | No       | The user name, if the CUPS server asks for a login. It is also shown as the owner of the print job.                                |
| password | No       | The password, if the CUPS server asks for a login.                                                                                 |
| mode     | No       | Set to `local` to print on this computer, or `remote` to print through a CUPS server. It is worked out from the URL when left out. |
| to       | No       | Another way to give printer names, separated by commas.                                                                            |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Print a notification on a printer set up on this computer:

```bash
apprise -vv -t "Backup Complete" -b "The nightly backup finished." \
   cups://HL-L8360CDW
```

Print on two printers at once:

```bash
apprise -vv -b "The server room is too warm." \
   cups://Office/Upstairs
```

Print a PDF on a printer shared by a CUPS server:

```bash
apprise -vv -b "Your invoice is attached." --attach=invoice.pdf \
   cups://printserver.lan/HL-L8360CDW
```

Print through a CUPS server that asks for a login, over an encrypted connection:

```bash
apprise -vv -b "Disk space is low." \
   "cupss://alice:secret@printserver.lan/HL-L8360CDW?verify=no"
```
