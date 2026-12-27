---
title: "Windows Toast"
description: "Send local Windows notifications with an icon, optional progress, an HTTPS button and updates in Notification Center."
sidebar:
  label: "Windows Toast"

group: desktop

schemas:
  - wintoast: insecure

has_local: true
has_image: true

sample_urls:
  - wintoast://
---

<!-- SPONSORS:BANNER -->
<!-- SERVICE:DETAILS -->

## Account Setup

Run Apprise in the signed-in user's Windows desktop session with Python 3.11 or later. This service uses the Windows Runtime on the computer running Apprise. A remote Docker container cannot display a notification on your PC using this URL.

1. Install Apprise with the optional Windows Runtime packages in your Python environment.

   ```powershell
   python -m pip install "apprise[wintoast]"
   ```

2. If you installed Python from the Microsoft Store, skip this step. Notifications use the Python sender shown in Windows settings. For unpackaged Python, register the sender once in PowerShell as the Windows user who will receive notifications. This creates a per-user registration. If the key already exists, verify that it belongs to Apprise before using it.

   ```powershell
   $key = 'HKCU:\Software\Classes\AppUserModelId\Apprise.WinToast'
   if (-not (Test-Path $key)) {
       New-Item -Path $key -Force | Out-Null
       New-ItemProperty -Path $key -Name DisplayName -Value 'Apprise' -PropertyType String
   }
   ```

3. Test delivery and open Notification Center with **Windows + N**. Windows controls banners, sound and how long each notification stays visible. If a message appears only in history, check **Settings → System → Notifications**, including **Do not disturb** and the banner settings for Python or Apprise.

   ```powershell
   apprise -t "Local test" -b "Notifications are ready" "wintoast://"
   ```

## Syntax

- `wintoast://`
- `wintoast://?sound=silent&image=no`

## Parameter Breakdown

| Variable | Required | Description                                                                   |
| -------- | -------- | ----------------------------------------------------------------------------- |
| sound    | No       | Use `default`, `silent` or `alarm`. Windows may override the requested sound. |
| image    | No       | Include the local Apprise status icon when available. Defaults to `yes`.      |
| group    | No       | Group related messages in Notification Center.                                |
| replace  | No       | Replace a previous message with the same ID in the same group.                |
| progress | No       | Show a whole percentage from `0` to `100`. Each send supplies a new value.    |
| link     | No       | Add an Open button for a URL-encoded HTTPS address. Avoid sensitive links.    |

Use up to 16 ASCII letters, digits, underscores, periods or hyphens for each group and replacement ID. Choose a distinct replacement ID per job.

<!-- TEMPLATE:SERVICE-PARAMS -->

## Examples

Show a backup in progress, then replace the same entry with a silent completion notice.

```powershell
apprise -t "Backup" -b "Copying files" "wintoast://?group=backup&replace=daily&progress=25"
apprise -t "Backup" -b "Finished" "wintoast://?group=backup&replace=daily&progress=100&sound=silent"
```

Add a button that opens the Apprise website when clicked.

```powershell
apprise -b "View the documentation" "wintoast://?link=https%3A%2F%2Fappriseit.com%2F"
```

## Next Steps

- **[Windows Notifications](../windows/)** uses the existing `windows://` service with pywin32.
