<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › How it counts

# How it counts

What's in each number `folder-size` shows, and why two programs can disagree about the size of a folder.

<img src="totals.png" width="75%" alt="The totals: Size, On disk, Files, Folders, and how it was scanned">

## Sizes

| | |
|---|---|
| **Size** | the length of each file, added up: what Explorer calls *Size* |
| **On disk** | the clusters each file takes on the disk: what Explorer calls *Size on disk*. It's less than the size for a compressed or sparse file, and more for many small files, each of which takes whole clusters |
| Very small files | a file of a few hundred bytes is kept inside NTFS's own record of it, and takes no cluster. Its size on disk is its size rounded up to 8 bytes, as NTFS reports it |
| A folder | everything under it: its own files, and every folder under it with theirs |
| **Modified** | for a folder, the newest change in it or under it |

## What's counted

| | |
|---|---|
| **Junctions, links and mount points** | aren't followed. What they point at is counted where it really is (or not at all, if that's outside what was scanned), so nothing is counted twice and a scan never goes round in a loop |
| **Hard links** | one file with names in several folders (Windows' `WinSxS` folder is full of them). Folder by folder, each name counts, as in Explorer. From the file table, each file counts once, in the folder of its first name, so a drive's total is the space really used |
| **What it can't read** | folder by folder, a folder it isn't allowed into is left out, marked *couldn't be read* in [Folders](folders.md), and the totals say how many there were: *3 folders couldn't be read*. The file table has everything, `System Volume Information` (restore points) included |
| **Deleted files** | from the file table, a folder that no longer leads up to the top of the drive (a record left over from something deleted) isn't counted, nor anything in it |
| **Files** and **Folders** | every file, and every folder under the one scanned, not counting that one |

## Units

As Windows writes them: in 1,024s, with one decimal: *1 byte*, *512 bytes*, *4.0 KB*, *13.6 GB*, *1.8 TB*.
Percentages have one decimal (*28.4 %*), and times are *40 ms*, *1.4 s* or *2 min 05 s*. Numbers and dates are
written the way Windows is set to write them.

## Why Explorer may say something else

Folder by folder, every name of a file counts, as Explorer does. From the file table, a hard-linked file
counts once, so a drive's total can be less than its folders added up in Explorer, and folders Explorer isn't allowed
into are counted too.

A scan is what was there when it ran. **Scan again** to see what's there now.

← [The right-click menu](right-click-menu.md) · [Contents](README.md) · [About and updates](about.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
