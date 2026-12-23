<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › Restart as administrator

# Restart as administrator

`folder-size` scans in one of two ways, and picks the faster one it's allowed. Reading a whole NTFS drive's own file
table is the fast one, and it needs the program to run as administrator. **Restart as administrator** starts it again
with those rights.

<img src="administrator-card.png" width="20%" alt="Scan a drive in seconds, with Restart as administrator">

## The card

At the bottom of the side, when it isn't running as administrator:

| | |
|---|---|
| **Scan a drive in seconds** | *As administrator, Folder Size reads an NTFS drive's own file table instead of opening every folder.* |
| **Restart as administrator** | starts `folder-size` again as administrator. Windows asks first. If you say yes, the new one scans what this one was scanning (or opens the sample again, if that's what this one had open) and this one closes. If you say no, nothing changes |

Once it runs as administrator, the card is a line instead: *Running as administrator: NTFS drives are read from their
file table, in seconds.*

It can also be started as administrator the way any program can: right-click `folder-size.exe` and choose Windows'
**Run as administrator**, or start it from a command prompt that runs as administrator.

## The two kinds of scan

| | When | How |
|---|---|---|
| **The file table** | the whole of a local NTFS drive (`C:\`, not a folder on it), running as administrator | reads the drive's master file table (the MFT) straight from the volume, in pieces of 4 MB, the next piece read while every processor picks the last one apart. Every file and folder is a record in it, with its name, the folder it's in and its size, so this is one big read instead of opening every folder |
| **Folder by folder** | any folder, any drive (USB, network, FAT or exFAT), with any rights | lists many folders at once, two threads for each processor (at least 4, at most 32), each folder in a call or two that give every entry's size and size on disk together |

Which one it used is in the totals: *read from the drive's file table*, or *every folder read* (or *3 folders couldn't
be read*).

A folder is always scanned folder by folder, even as administrator, and so is a drive that isn't NTFS. A drive
whose file table can't be read as expected (one so spread out that its own pieces are listed in other records, say)
is scanned folder by folder instead, without a message.

## What's different

| | The file table | Folder by folder |
|---|---|---|
| Speed | a whole drive in seconds | depends on how many folders there are, and on the drive |
| While it scans | *Reading the file table…*, with a bar that fills, then *Putting the folders together* | *Scanning…*, with the folder it's reading |
| Folders it isn't allowed into | none: it reads everything, `System Volume Information` (restore points) too | left out, and marked *couldn't be read* |
| A file with several names (a hard link) | counted once, under its first name | counted under each name, as Explorer does |

[How it counts](how-it-counts.md) has the detail.

← [Drives and scanning](drives-and-scanning.md) · [Contents](README.md) · [Folders](folders.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
