---
title: "IPP Printer Notifications"
description: "Print notifications and attachments such as PDFs or photos on a network printer using IPP, including AirPrint and Mopria printers or a CUPS server."
sidebar:
  label: "IPP Printer"

source: https://www.pwg.org/ipp/

schemas:
  - ipp: insecure
  - ipps

has_attachments: true
has_selfhosted: true

keywords: "Internet Printing Protocol, AirPrint, Mopria"

body_formats:
  - text

sample_urls:
  - ipp://{host}
  - ipps://{host}:{port}
  - ipps://{user}:{password}@{host}/{fullpath}
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Almost every network printer made in the last decade speaks IPP (Internet Printing Protocol), including anything that supports AirPrint, Mopria or IPP Everywhere. No account or driver is needed.

1. Find your printer's address. Most printers show their IP address on their display or on a printed network status page.
2. Use that address in your Apprise URL, such as `ipp://192.168.1.50`.

Each notification is printed as a simple page of text. Long messages carry on to more pages. Attachments, such as a PDF or a photo, are printed as they are, each as its own print job. Most printers accept PDF and JPEG files.

The printed page covers Western European languages, and a few low-cost printers only accept images rather than PDF. To print other languages, or on one of those printers, add the printer to CUPS on a computer and use [`cups://`](/services/cups/) instead.

:::tip
Printers often use a self-signed certificate. Add `?verify=no` when you use `ipps://` with one of them.
:::

:::note
Apprise Server turns this service off by default so that callers cannot print on your network. Remove `ipp` from `APPRISE_DENY_SERVICES` to use it there.
:::

## Syntax

Valid syntax is as follows:

- `ipp://{host}`
- `ipp://{host}:{port}`
- `ipp://{host}/{fullpath}`
- `ipp://{host}:{port}/{fullpath}`
- `ipp://{user}@{host}/{fullpath}`
- `ipp://{user}:{password}@{host}:{port}/{fullpath}`
- `ipps://{host}`
- `ipps://{host}:{port}`
- `ipps://{host}/{fullpath}`
- `ipps://{host}:{port}/{fullpath}`
- `ipps://{user}@{host}/{fullpath}`
- `ipps://{user}:{password}@{host}:{port}/{fullpath}`

## Parameter Breakdown

| Variable | Required | Description                                                                                                                                                       |
| -------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| host     | Yes      | The IP address or host name of your printer or print server.                                                                                                      |
| port     | No       | The port the printer listens on. The default is **631** for both **ipp://** and **ipps://**.                                                                      |
| fullpath | No       | The printer's path. The default is `/ipp/print`, which AirPrint and IPP Everywhere printers use. A CUPS print server keeps each printer under `/printers/{name}`. |
| user     | No       | The user name, if your printer or print server asks for a login. It is also shown as the owner of the print job.                                                  |
| password | No       | The password, if your printer or print server asks for a login.                                                                                                   |

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Print a notification on the printer at `192.168.1.50`:

```bash
apprise -vv -t "Backup Complete" -b "The nightly backup finished." \
   ipp://192.168.1.50
```

Print over an encrypted connection to a printer with a self-signed certificate:

```bash
apprise -vv -t "Backup Complete" -b "The nightly backup finished." \
   "ipps://192.168.1.50/?verify=no"
```

Print a PDF along with the message:

```bash
apprise -vv -b "Your invoice is attached." --attach=invoice.pdf \
   ipp://printer.local
```

Print on a printer shared by a CUPS print server:

```bash
apprise -vv -b "Disk space is low." \
   ipp://cups.local/printers/office
```
