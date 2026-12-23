<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › Drives and scanning

# Drives and scanning

The window has two parts: down the side, the drives to scan; beside them, what was scanned, its totals, and what was
found in it. Click a drive, or choose a folder, and `folder-size` adds up every folder under it.

![The window, after a scan of the sample's C: drive](folders.png)

## Down the side

| | |
|---|---|
| **Drives** | every drive of the PC that's ready: its own disks, USB drives and network drives. Each is its name and letter (*Local Disk (C:)*, or the drive's own label), a bar of how full it is, and *101.4 GB free of 443.6 GB*. A drive with no label is *Local Disk*, *USB Drive* or *Network Drive*. Click one to scan the whole of it |
| **Choose a folder…** | Windows' own folder picker, *Choose a folder to scan*. The folder chosen is scanned at once |
| **Scan a drive in seconds** | shown when it isn't running as administrator, with **Restart as administrator**: see [Restart as administrator](administrator.md). As administrator, it's a line instead: *Running as administrator: NTFS drives are read from their file table, in seconds.* |
| **About** | who makes it, its version, and whether there's a newer one, in a window of its own: see [About and updates](about.md) |

The list of drives is read again each time the window comes to the front (except while scanning), so a USB drive
plugged in since shows up, and the free space is up to date. The drive that was scanned stays chosen.

## What was scanned

At the top, the name of what was scanned (*Local Disk (C:)* for a drive, or the folder's name) and, under it, its full
path. Before the first scan they say *What's taking up the space?* and *Pick a drive, or a folder.*

| | |
|---|---|
| **Up** | scans the folder that the scanned folder is in. Not there for a whole drive |
| **Stop** | stops the scan under way. It's there only while scanning |
| **Scan again** | scans the same drive or folder again, to see what has changed |

## The totals

<img src="totals.png" width="75%" alt="The totals of a scan">

Under the title, once a scan is done:

| | |
|---|---|
| **Size** | the size of every file under it, added up |
| **On disk** | the space they take on the disk |
| **Files** | how many files |
| **Folders** | how many folders, not counting the one scanned |
| The time | how long the scan took (*40 ms*, *1.4 s*, *2 min 05 s*), and how: *read from the drive's file table*, *every folder read*, or *3 folders couldn't be read* |

With the sample (`folder-size --sample`), it says **Sample** and *made-up data: nothing was scanned*.
[How it counts](how-it-counts.md) says what's in each number.

## Scanning

Click a drive, choose a folder, or name one on the [command line](command-line.md). While it scans, the totals give
way to how far it has got:

| | |
|---|---|
| *Scanning… 52,310 files, 18.4 GB in 9,870 folders* | folder by folder: the files, their size and the folders so far; the bar moves, and under it is the folder it's reading |
| *Reading the file table… 412,000 files, 140.2 GB* | as administrator, a whole NTFS drive: the bar fills as the file table is read, then *Putting the folders together* |
| The time | how long it has taken so far, at the right |

Clicking another drive or folder while one is scanning stops that scan and starts the new one. Clicking the drive
that's being scanned, or that was just scanned, does nothing: **Scan again** scans it again.

**Stop** ends it at once. If the scan before was of the same drive or folder, its totals and lists stay as they were;
otherwise it says *Not scanned* and *Stopped. Scan again to see the whole of it.*

Once it's done, the totals come up, with what was found in four views: on **Folders** the first time, and after that
on the one last chosen.

| | |
|---|---|
| [**Folders**](folders.md) | every folder added up, largest first, as a tree |
| [**Treemap**](treemap.md) | each folder a block as big as its share |
| [**Largest files**](largest-files.md) | the 1,000 largest files, wherever they are |
| [**File types**](file-types.md) | the space by extension |

Before the first scan they can't be chosen, and the space below says *Nothing scanned yet* and *Pick a drive on the
left to begin.*

## The look

It follows Windows' light or dark mode and accent colour. `--theme light` or `--theme dark` on the
[command line](command-line.md) sets one or the other instead. The window opens at 1,320 by 860 (at 100%), in the
middle of the screen, and can be made as small as 900 by 560.

[Contents](README.md) · [Restart as administrator](administrator.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
