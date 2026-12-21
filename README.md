<div align="center">

# USB Show

**Recover hidden files and folders on USB drives — free portable tool for Windows**

![Guide](https://img.shields.io/badge/Guide-Unofficial-lightgrey)
![Platform](https://img.shields.io/badge/Platform-Windows-informational)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)

</div>

---

USB Show is a small, free portable utility for Windows that reveals files and folders hidden on USB drives — the classic symptom of a USB shortcut virus. Pick the drive, click one button, and your hidden files show up again in File Explorer.

> **Guide repository:** This repository is an independent guide maintained for learning purposes. For the download and full guides, visit [USB Show](https://usbshow.com/).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Start](#quick-start)
- [How to Use](#how-to-use)
- [Documentation](#documentation)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Links](#links)
- [Disclaimer](#disclaimer)

## Overview

USB malware often hides your real files and replaces them with shortcuts. The files are still on the drive — they just carry hidden and system attributes. USB Show clears those attributes on the whole drive in one click, so everything becomes visible again. It deletes nothing, renames nothing, and needs no installation.

## Features

- Recover hidden files and folders on USB drives in one click
- Portable single .exe, about 108 KB — no installation
- Works on Windows 11, 10, 8 and 7 (32/64-bit)
- Also works on hard disks and other removable storage
- Freeware, no paid edition
- No internet connection or account needed

## Quick Start

1. Download USB Show from the website below.
2. Scan the downloaded zip with Microsoft Defender.
3. Extract the zip and run the .exe. If SmartScreen appears, click **More info → Run anyway**.
4. Plug in the USB drive and select its drive letter.
5. Click the recover button and wait for it to finish.

Full details are in the [Installation Guide](docs/installation.md).

## How to Use

- Plug in the infected stick and dismiss any notification.
- Run USB Show and switch the language to English if needed.
- Select the drive letter (check it in File Explorer → This PC).
- Click **"Recovery the hide files"** and wait.
- Open the drive, then delete .lnk shortcuts, `autorun.inf` and unknown scripts.
- Scan the drive with your antivirus before opening recovered files.

See the [Usage Guide](docs/usage.md) for more detail.

## Documentation

| Guide | Description |
| --- | --- |
| [Installation](docs/installation.md) | Download and run safely |
| [Usage](docs/usage.md) | Recover hidden files step by step |
| [FAQ](docs/faq.md) | Common questions, answered |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for common problems |

## FAQ

**Is USB Show free?**
Yes. It is freeware with no paid edition. Be suspicious of sites offering "USB Show Pro" or license keys — they don't exist.

**Is USB Show safe?**
It only changes file attributes so hidden files become visible. It doesn't delete, upload or install anything. The real risk is a tampered copy from an untrustworthy site, so verify the download size (about 108 KB) and scan it first.

**Can it recover deleted files?**
No. USB Show reveals hidden files; it cannot recover permanently deleted or overwritten files, and it is not an antivirus.

More answers are in the [FAQ](docs/faq.md).

## Troubleshooting

- **"Windows protected your PC" (SmartScreen):** confirm the file name and size, then click **More info → Run anyway**.
- **Nothing happens when you double-click:** check Windows Security → Protection history for a block.
- **Drive not listed:** the drive has no letter — assign one in Disk Management (Win + X → Disk Management).
- **Files still hidden:** run USB Show again as Administrator, or use the built-in command `attrib -h -r -s /s /d E:\*.*` (replace E with your drive letter).

## Links

- [USB Show](https://usbshow.com/) — download and guide website

## Disclaimer

This is an independent educational guide. USB Show was originally developed by LDC and is distributed as freeware. Always scan recovered drives with an antivirus, because revealing hidden files also reveals malware.
