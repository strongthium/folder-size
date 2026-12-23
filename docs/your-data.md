<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › Your data

# Your data

What `folder-size` reads, what it changes, and what it sends. In short: it reads your disks, keeps what it found only
in memory, changes nothing unless you move something to the Recycle Bin, and sends nothing anywhere unless you open
About.

## What it reads

| | |
|---|---|
| Folder by folder | the names, sizes, sizes on disk and dates of the files and folders under what's scanned, from the folders' listings: it doesn't open the files |
| From the file table | as administrator, a whole NTFS drive's file table, read straight from the volume: the same names, sizes and dates, of everything on the drive |
| The drives | each drive's name, letter, size and free space, for the side |

## What it keeps

Nothing. A scan lives in memory until the window is closed or another scan replaces it; it isn't saved, and there
are no settings, no history and no log. It keeps folders, not files, so even a scan of millions of files takes
little memory: a folder's files are read again when they're opened in [Folders](folders.md).

To remove `folder-size`, delete `folder-size.exe`. There's nothing of it anywhere else on the PC.

## What it changes

| | |
|---|---|
| **Move to the Recycle Bin…** | the only change it ever makes to your disks, after asking, with Windows' own progress. Nothing is ever deleted outright |
| **Copy path** | puts a path on the clipboard |
| **Open**, **Show in Explorer** | start Explorer, or the program Windows opens a file with |
| An update | replaces `folder-size.exe` with the new version, when **Update to … and restart** is pressed: see [About and updates](about.md) |

## What it sends

Nothing about your disks is sent anywhere. The only connections it makes are from the [About](about.md) window:

| | |
|---|---|
| The update check | each time About opens, or **Check again** is pressed: a question to `api.github.com` for the latest release of `folder-size`. GitHub sees your address, and which program and version asked (`folder-size/1.0.0.1`) |
| An update | only when **Update to … and restart** is pressed: the release's `SHA256SUMS` and zip, downloaded from GitHub |
| Links | open in your web browser, only when clicked |

With the sample (`--sample`), About doesn't ask GitHub at all.

← [Messages](messages.md) · [Contents](README.md)

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
