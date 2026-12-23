<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › Folders

# Folders

Every folder of the scan added up, largest first, as a tree: open a folder to see the folders in it, largest first,
down to the files. It's the first of the four views, and the one a scan opens on.

In the picture, the sample in dark mode, opened down into a game library: 108.5 GB, nearly all of it two games.

![Folders, in dark mode: down into a game library](folders-dark.png)

## The lines

Each line is one of three things:

| | |
|---|---|
| A folder | with a folder icon. Everything under it is added up: its own files and every folder under it |
| `[24 files]` | a folder's own files together, not those in the folders under it, as one line (`[1 file]` for one). It opens to list them |
| A file | one of those files, with a page icon |

The first line is what was scanned (`C:\`, or the folder's whole path), open. Each line further in is indented under
the folder it's in. A folder that couldn't be read (folder by folder, one it isn't allowed into) says *couldn't be
read* beside its name, and counts as empty.

## The columns

| | |
|---|---|
| **Name** | the folder's or file's name, with an arrow before it to open it |
| **Size** | everything under it, added up: what Explorer calls *Size* |
| **Share of folder** | its share of the size of the folder it's in, as a bar and a percentage. The first line is 100.0 % |
| **On disk** | the space it takes on the disk. See [How it counts](how-it-counts.md) |
| **Files** | how many files are under it, in it and in every folder under it. Blank for a file |
| **Folders** | how many folders are under it. Blank for a file and for a folder's files |
| **Modified** | the newest change in it or under it; for a file, when it was last changed. Blank for a folder's files |

Click a column's heading to sort by it, and again to turn the order round. Sizes, counts and dates sort largest or
newest first, and names from A. **Share of folder** sorts as **Size** does. What's open stays open. Sorted by name, a
folder's files stay last.

## Opening and closing

| | |
|---|---|
| The arrow before a name | opens it, or closes it |
| Double-click | opens or closes a folder or a folder's files |
| **→** | opens the chosen line |
| **←** | closes the chosen line; on a closed one, goes up to the folder it's in |
| **Enter** | opens or closes the chosen line |
| **↑** **↓** | choose the line above or below |
| Right-click | the [right-click menu](right-click-menu.md): open, show in Explorer, copy the path, show in the treemap, scan just that folder, or move it to the Recycle Bin |

A scan keeps folders, not files, so a folder's files are read again from the disk when its `[24 files]` line is opened
(the mouse pointer is busy for that moment). They're what's there then, in the order the list is sorted by; if the
folder can't be read any more, the list is empty. Only the lines on the screen are made, so a folder with 50,000 lines
in it opens at once.

`folder-size --sample --expand Users\Alex` opens the folders down to `Users\Alex` and chooses it, as in the picture on
[Drives and scanning](drives-and-scanning.md). See [The command line](command-line.md).

After something is moved to the Recycle Bin, the lines are made again with the new sizes, keeping what's open and
what's chosen.

← [Restart as administrator](administrator.md) · [Contents](README.md) · [Treemap](treemap.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
