---
title: "Privacy"
description: "This fork does not collect or send usage statistics. Update checks and downloads use"
sidebar:
  order: 150
---

This fork does not collect or send usage statistics. Update checks and downloads use [GitHub Releases](https://github.com/yunis-du/shell-rs/releases).

- **Promotions on the start page**: while the start page shows, at most every 3 hours, ShellRS reads the promotions and their pictures from shellrs.com (the pictures are on shellrs.com too), sending only ShellRS’s version number, the operating system and the CPU architecture, as the update check does. There is no switch; when they can’t be read, none show.

## Sync

With Sync on, ShellRS writes your data, encrypted, to the folder you chose (the cloud drive’s own app uploads it) or uploads it to the WebDAV server or S3 bucket you entered; ShellRS connects to no sync server of its own. The files are encrypted whole, the device’s name (the computer’s), system and ShellRS version included; see “Sync”.
