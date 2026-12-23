<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › The command line

# The command line

`folder-size` is a window, but what it opens on can be set when it starts: from a command prompt, a shortcut's
*Target*, or a script.

```
folder-size [folder] [--sample] [--theme light|dark] [--view folders|treemap|largest|types] [--expand path] [--about]
```

## Switches

| | |
|---|---|
| *folder* | scans that folder or drive at once: `folder-size D:\Photos`, `folder-size C:\`. A path with spaces goes in quotes |
| `--sample` | shows the made-up PC of the manual's pictures instead of scanning anything: a C: drive with Windows, a few programs and games, and the photos, videos and downloads of someone called Alex, and two more drives, D: and E:. A folder given with it is not scanned |
| `--theme light`, `--theme dark` | light or dark, rather than following Windows' own setting |
| `--view folders`, `treemap`, `largest` or `types` | opens on that view rather than on **Folders** |
| `--expand Users\Alex` | opens the folders, in **Folders**, down to that one (under what was scanned) and chooses it. If a name along the way isn't there, it stops at the folder before |
| `--about` | opens the About window as well |

`--view` and `--expand` work with `--sample`. With a folder to scan, the scan isn't done by the time the window
opens, and it opens on **Folders**, as usual.

Anything else starting with `--` is passed over. If more than one folder is given, the last is scanned.

`--wait-for` followed by a process number is what an update starts the new program with: it waits (up to 15 seconds)
for the old one to close, then deletes the old one's file. See [About and updates](about.md). There's no need to
use it.

## Examples

```
folder-size D:\Photos                     # scans that folder at once
folder-size "D:\Old backups"              # a path with spaces, in quotes
folder-size --sample                      # the made-up PC of the pictures, nothing scanned
folder-size --theme dark                  # dark, whatever Windows is set to
folder-size --sample --view treemap       # the sample, on the treemap
folder-size --sample --expand Users\Alex  # the sample, open down to Users\Alex
folder-size --about                       # opens About as well
```

## With the sample

Nothing on the disk is read or changed, and GitHub isn't asked about updates:

| | |
|---|---|
| The drives | the made-up ones. Clicking one does nothing, and **Choose a folder…** asks for a folder but scans nothing |
| The totals | **Sample**, *made-up data: nothing was scanned*, and the path says *made-up sample data* |
| **Up** and **Scan again** | not there |
| The [right-click menu](right-click-menu.md) | only **Copy path** and **Show in the treemap** can be chosen |
| [About](about.md) | *Not checked*, *This is the sample, so GitHub isn't asked.* |
| **Restart as administrator** | starts it again as administrator, with the sample |

## As administrator

To scan whole NTFS drives from their file table, start it from a command prompt that runs as administrator, or use
**Restart as administrator**: see [Restart as administrator](administrator.md).

← [About and updates](about.md) · [Contents](README.md) · [Messages](messages.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
