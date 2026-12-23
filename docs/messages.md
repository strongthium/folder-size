<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › Messages

# Messages

What `folder-size` can say when something doesn't go as planned, where it says it, and what to do.

## Scanning

In the totals, under the title:

| | |
|---|---|
| *Not scanned*, *Stopped. Scan again to see the whole of it.* | **Stop** was pressed before the scan was done. **Scan again** scans it from the start |
| *Not scanned*, *D:\Old isn't there.* | the folder has gone, or the drive isn't there any more (a USB drive taken out, say). Choose another |
| *Not scanned*, and another reason | the folder couldn't be scanned at all, for the reason given, in Windows' own words |
| *3 folders couldn't be read* | the scan is done, but folder by folder it wasn't allowed into 3 folders: they're left out, and marked *couldn't be read* in [Folders](folders.md). As administrator, the file table of a whole NTFS drive has everything |

## Opening and the Recycle Bin

| | |
|---|---|
| A message titled *Folder Size*, with Windows' reason | **Open** or **Show in Explorer** couldn't start Explorer or the file's program: the file has gone since the scan, say, or no program opens that kind of file |
| *Move "…" to the Recycle Bin?* | the question before anything is moved: see [The right-click menu](right-click-menu.md). **Cancel** moves nothing |
| Windows' own messages while moving | Windows' progress, its question if something is too big for the Recycle Bin and would be deleted for good, and its message if something can't be moved (a file in use). If the move fails or is cancelled, the lists stay as they were: **Scan again** to see what's there now |

## About and updates

In the [About](about.md) window, under the version:

| | |
|---|---|
| *Couldn't ask GitHub for the latest version* | with one of these under it |
| *GitHub has had too many questions from this address for now. Try again in an hour.* | GitHub limits how often one address can ask. Wait, then **Check again** |
| *GitHub took too long to answer.* | no answer within 20 seconds: the connection is down or slow. **Check again** later |
| *GitHub's answer couldn't be read.* | GitHub answered with something other than a release |
| *GitHub's latest release is called "…", which isn't a version.* | the latest release's name isn't a version of four numbers |
| Another reason | Windows' or the network's own words: no connection, a name that can't be found, and so on |

When **Update to … and restart** doesn't work, it says *The update wasn't installed*, then one of these, and then
*You can download it from the release's page instead: What's new.*:

| | |
|---|---|
| *This program can't be replaced from here: … needs an administrator to change it.* | the program is in a folder only an administrator can change, `C:\Program Files` say. Download it with **What's new** and put it in place yourself, or keep `folder-size.exe` in a folder of your own |
| *The download of folder-size-….zip doesn't match the release's SHA256SUMS, so nothing was changed.* | the download was damaged on the way. Try again |
| *The release has no folder-size-….zip.*, *The release has no SHA256SUMS to check it against.* or *SHA256SUMS doesn't list folder-size-….zip.* | the release is missing a file the update needs. Download it by hand from **What's new** |
| *The download doesn't hold folder-size.exe.* | the zip isn't what the update expected. Download it by hand |

## Restart as administrator

If Windows asks whether to let `folder-size` make changes and the answer is no, nothing happens: it goes on as it
was, without the file table.

← [The command line](command-line.md) · [Contents](README.md) · [Your data](your-data.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
