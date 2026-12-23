<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › The right-click menu

# The right-click menu

What can be done with a folder or a file: right-click its line in [Folders](folders.md) or
[Largest files](largest-files.md), or its block in the [Treemap](treemap.md). The right-clicked line is chosen
first.

<img src="right-click-menu.png" width="17%" alt="The right-click menu of a folder">

## The menu

| | |
|---|---|
| **Open** | a folder in Explorer; a file with the program Windows opens it with |
| **Show in Explorer** | the folder it's in, in Explorer, with it selected |
| **Copy path** | puts its whole path on the clipboard |
| **Show in the treemap** | that folder, in the [Treemap](treemap.md) |
| **Scan this folder** | a new scan of just that folder, in place of this one |
| **Move to the Recycle Bin…** | after asking: see below |

Not every item is there for everything:

| | |
|---|---|
| A folder | all six. **Scan this folder** and **Move to the Recycle Bin…** are greyed out for the folder that was scanned, and **Show in the treemap** for a folder whose size is 0 |
| A file | **Open**, **Show in Explorer**, **Copy path** and **Move to the Recycle Bin…** |
| A folder's files (`[24 files]`, or a paler block in the treemap) | **Open**, **Show in Explorer** and **Copy path**, of their folder. **Show in the treemap** and **Scan this folder** are there but greyed out |

With the sample (`--sample`) there's nothing on the disk to open or change: only **Copy path** and **Show in the
treemap** can be chosen.

If Windows can't open something (it has gone since the scan, say), a message titled *Folder Size* gives Windows'
reason.

## Moving to the Recycle Bin

<img src="recycle-bin-question.png" width="25%" alt="Move &quot;Vacation 2026&quot; to the Recycle Bin? 21.0 GB in 88 files and 2 folders">

**Move to the Recycle Bin…** asks first: the name, and for a folder, its size and how many files and folders are in
it; for a file, its size. **Cancel** is the default, so **Enter** moves nothing.

**OK** moves it with Windows' own progress, as Explorer does. Windows asks again if it's too big for the Recycle Bin
and would be deleted for good, and says so if it can't be moved (a file in use, say). Nothing is ever deleted
outright by `folder-size` itself.

Once it has gone, without scanning again:

| | |
|---|---|
| The totals | less what went |
| [Folders](folders.md) | the sizes of every folder above it, with what's open and what's chosen kept |
| [Treemap](treemap.md) | laid out again; if it was showing what went, it goes back out to the folder that held it |
| [Largest files](largest-files.md) | without what went |
| The drives | their free space read again |

[File types](file-types.md) stays as the scan found it. If the move was cancelled or failed, nothing changes.

To get something back, open the Recycle Bin and restore it, as with anything else deleted in Windows.

← [File types](file-types.md) · [Contents](README.md) · [How it counts](how-it-counts.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
