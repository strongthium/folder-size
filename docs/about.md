<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[folder-size](../README.md) › [Manual](README.md) › About and updates

# About and updates

Getting `folder-size`, and keeping it up to date from its **About** window.

## Installing

There's nothing to install. Download the zip of the latest release from
[Releases](https://github.com/strongthium/folder-size/releases/latest), or take `folder-size.exe` straight from the
repository's [`public/`](../public) folder, which always holds the latest build, and run it from wherever you put it.

| | |
|---|---|
| Windows | 10 or 11, on an x64 PC |
| .NET | the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) or a later one, which Microsoft Update keeps patched |
| The zip | `folder-size-<version>-win-x64-needs-dotnet.zip`, with `folder-size.exe` in it. Each release also has `SHA256SUMS`, the checksum of the zip |

To remove it, delete `folder-size.exe`: it keeps nothing anywhere else (see [Your data](your-data.md)).

## The About window

**About**, at the bottom of the side, opens it in a window of its own, *About Folder Size*, so that what was scanned
stays on the screen. Clicking **About** again while it's open brings it to the front.

<img src="about.png" width="72%" alt="About Folder Size">

From the top:

| | |
|---|---|
| The banner | Strongthium Labs; click it to open strongthium.com |
| **Strongthium Folder Size** | the program's icon and name, *Version 1.0.0.1*, and what it is: free and open source, under the MIT license |
| The update check | whether there's a newer version: see below |
| **What we do** | what Strongthium Labs makes, with links to **strongthium.com**, **About us** and **All our free tools** |
| **More from Strongthium** | Strongthium's other software, each with a line on what it does and a link to its page: Guard, Mail, Chat, Remote, SMS, Work, Registry, DotCF and Convey |
| The links | **Source code**, **License**, **Report a vulnerability**, **Dev.to**, **X**, **YouTube** and **Bluesky** |

Every link opens in your web browser.

## The update check

Each time the About window opens, it asks GitHub for the latest release of `folder-size`, and says:

| | |
|---|---|
| *Asking GitHub for the latest version…* | while it asks, with a moving bar. It gives up after 20 seconds |
| *You have the latest version.* | nothing to do |
| *Version 1.0.0.2 is out. You have 1.0.0.1.* | with **Update to 1.0.0.2 and restart** and **What's new** |
| *This is newer than the latest release, 1.0.0.1.* | a build newer than any release |
| *Couldn't ask GitHub for the latest version* | with the reason under it: see [Messages](messages.md) |
| *Not checked* | with the sample (`--sample`), which never asks GitHub |

| | |
|---|---|
| **Check again** | asks again |
| **What's new** | opens the latest release's page on GitHub |
| **Update to … and restart** | installs the new version: see below |

## Updating

**Update to … and restart**:

1. downloads the release's `SHA256SUMS` and its zip, with a bar of how far it has got (*Downloading version …*);
2. checks the zip against the checksum in `SHA256SUMS`, and stops, changing nothing, if they don't match;
3. takes `folder-size.exe`, and nothing else, out of the zip;
4. moves the running `folder-size.exe` aside, as `folder-size.exe.old`, and puts the new one in its place;
5. starts the new one (*Starting version …*) and closes this one. The new one waits for the old one to close, then
   deletes `folder-size.exe.old`.

If the new one won't start, the old one is put back. If the program's folder can't be changed without an
administrator (`C:\Program Files`, say), it says *The update wasn't installed* and why, and the new version can be
downloaded by hand from **What's new**.

Only files from `folder-size`'s own releases on GitHub are downloaded. The checksums come with the release, so they
catch a damaged download, not a release that was tampered with.

The download goes into a folder of its own in Windows' temporary folder, and is deleted once the update is done or
has failed. GitHub sees that the question came from your address, and which program and version asked
(`folder-size/1.0.0.1`).

← [How it counts](how-it-counts.md) · [Contents](README.md) · [The command line](command-line.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <b>Folder Size</b> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <a href="https://github.com/strongthium/video-dispatch">Video Dispatch</a> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
