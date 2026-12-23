<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › Treemap

# Treemap

The folder as a map: each folder in it a block as big as its share, with the folders in it inside it. The largest
blocks are where the space went, at a glance.

![Treemap, with the mouse over a game's data](treemap.png)

## The blocks

| | |
|---|---|
| A block | a folder, as big as its share of the folder shown. The folders in it are inside it, largest first, as deep as there's room for (ten levels at most) |
| Its heading | the folder's name, and its size at the right, where the block is big enough for the folders in it to go under a heading. A smaller block has its name and size inside it, or just its name |
| Its colour | the folder it's in at the top: every block inside *Users* is a paler shade of its blue, and so on. Ten colours, in turn |
| A paler block | a folder's own files together, *4 files* or *1 file*, with their size: here, the 28.9 GB block at the top level is `pagefile.sys`, `hiberfil.sys` and the other files at the top of the drive |

A folder with nothing in it has no block, and nor does one too small to draw. Blocks are laid out again whenever the
window changes size.

## Above the blocks

| | |
|---|---|
| **←** | *The folder it's in*: goes back out one folder. Greyed out at the top, the folder that was scanned |
| The folder shown | its path and size: *C:\ · 339.0 GB* |
| At the right | the block under the mouse: its path and size, or for a folder's files, *Files in* and the folder's name, and their size. The block itself is outlined |

## Mouse

| | |
|---|---|
| Click a block | goes into that folder: it fills the map. A block of a folder's files goes into the folder they're in, unless that's the one shown |
| **←** | back out, one folder at a time |
| Right-click a block | the [right-click menu](right-click-menu.md), for that folder. On a folder's files, only **Open**, **Show in Explorer** and **Copy path** (of their folder) can be chosen |

**Show in the treemap**, in the right-click menu of a folder in the [Folders](folders.md) view, opens this view on
that folder. `folder-size --sample --view treemap` opens on it (see [The command line](command-line.md)).

After something is moved to the Recycle Bin, the map is laid out again; if the folder shown was what went (or was in
it), the map goes back out to the folder that held it.

← [Folders](folders.md) · [Contents](README.md) · [Largest files](largest-files.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
