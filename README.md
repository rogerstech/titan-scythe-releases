<p align="center"><img src="docs/icon.png" width="96" alt="Titan Scythe"></p>

# Titan Scythe

Uninstall programs in bulk, keep them from coming back, and optimize Windows 10 and Windows 11.

**[⬇ Download the latest version](https://github.com/rogerstech/titan-scythe-releases/releases/latest)**: `TitanScythe-Setup-<version>.exe`, or the portable `.zip`

Free to use ([license](LICENSE.txt)). This repository only hosts the releases.

## What it does

**Uninstall**
- Lists desktop programs and Microsoft Store apps for every user on the PC, and removes as many as you tick in one go.
- Removes most programs silently (MSI, Inno Setup, NSIS, Squirrel); anything else opens its own uninstaller.
- Creates a system restore point first.
- Cleans up leftovers afterwards. Folders and shortcuts go to the Recycle Bin; registry keys are backed up to `.reg` first.
- Finds and clears broken Programs and Features entries.

**Reinstall Guard**
- Flags apps that Windows Update or the Microsoft Store are known to put back, and blocks them where a reliable block exists.
- Covers sponsored apps, new Outlook, Dev Home, Teams Chat, Copilot, Widgets, manufacturer driver apps, PC Health Check and OneDrive.
- Removed Store apps also stay off new user accounts and survive feature updates.
- Every guard can be turned off again, and the previous settings come back.
- Optional scheduled task that re-applies guards after Windows updates.
- Hide individual Windows updates.

**Optimize**
- Performance and cleanup scripts for Windows 10 and 11, with their options as checkboxes.
- Preview mode where supported, and restore scripts for the reversible ones.

**Updates** come from this page only when you click *Check for updates*. Titan Scythe never updates by itself.

## Requirements

- Windows 10 or Windows 11 (64-bit or 32-bit)
- Administrator rights
- .NET Framework 4.7.2 or newer, already built into Windows 10 version 1903+ and all of Windows 11

## Windows SmartScreen

Releases are not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. You can check the download against `SHA256SUMS.txt` in each release:

```powershell
Get-FileHash .\TitanScythe-Setup-0.1.0.exe -Algorithm SHA256
```

## Use with care

Titan Scythe removes software, deletes leftover files and registry keys, and changes Windows settings. Everything it deletes from the registry is backed up, folders go to the Recycle Bin, and guards are reversible. Still, review what you tick, and back up important data first. Provided as is, without warranty (see the [license](LICENSE.txt)).

Copyright © 2026 Adam Rogers.
