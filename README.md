# MobaXterm 26.6 Download for Windows 10/11 — Terminal with X11 and SFTP

MobaXterm is a Windows terminal that brings the Unix toolbox along: an embedded X server, SSH and SFTP, a session manager, GNU utilities and a package repository for extra commands. Open an SSH session and an SFTP pane follows the remote directory automatically, which removes the usual scp round trip. The Home edition is a portable zip — unpack, run, and the settings stay in an .ini file next to the executable.

Everything runs on top of a Cygwin-like root filesystem that MobaXterm unpacks into its own folder or into `%TEMP%` on first start. That root is why `ls`, `grep`, `awk`, `ssh` and `X11` behave as they do on a Linux box: the binaries are real ports, not cmd.exe wrappers. The X server listens on display `:0`, so an SSH session that requests X11 forwarding gets `DISPLAY` set before the shell prompt appears, and a remote GUI program draws into a normal Windows window without a separate Xming install.

<p align="center">
  <a href="https://mobaxterm.mobatek.net/download-home-edition.html">
    <img src="https://img.shields.io/badge/DOWNLOAD-MobaXterm_26.6.0.5560-1B5E9B?style=for-the-badge&logo=windows&logoColor=white" alt="Download MobaXterm">
  </a>
</p>

| | |
|---|---|
| **Version** | 26.6.0.5560 |
| **Package** | `MobaXterm_Installer_v26.6.zip` — 43.6 MB |
| **Architecture** | x64 / x86 |
| **Platform** | Windows 10, Windows 11, Windows Server 2016+ |
| **License** | Free Home edition, paid Professional |

## Download

| Package | Size | Link |
|---|---|---|
| **MobaXterm 26.6.0.5560** | 43.6 MB | [Download](https://mobaxterm.mobatek.net/download-home-edition.html) |

The link opens the download page, where the Home edition archive for this version sits at the top. The archive behind that link is the same one described on this page.

## Works with

- Windows 11 (x64)
- Windows 10 22H2 and newer
- Windows Server 2016 / 2019 / 2022
- Home edition runs from a USB stick
- Remote hosts running any OpenSSH server with X11 forwarding enabled

## SHA-256 checksum

```
C4840FFFEBF0F722E68F9279F9C57AFF8782EE5FC46F1F397FB19DBF2A58DCF1  MobaXterm_Installer_v26.6.zip
```

```powershell
Get-FileHash .\MobaXterm_Installer_v26.6.zip -Algorithm SHA256
```

Any deviation from this digest means the archive did not arrive intact.

## Install

1. Download the Home edition archive and unpack it to a folder you can write to.
2. Run `MobaXterm_Personal_26.6.exe`; the Professional build carries a different executable name.
3. Create an SSH session, set the host, user and key, and tick **Follow terminal folder** for the SFTP pane.
4. No silent switch exists — for mass deployment push the unpacked folder and the `MobaXterm.ini` alongside it.

## What it does

- Built-in X server for remote GUI applications over SSH
- SSH, telnet, RDP, VNC, SFTP and COM-port sessions in tabs
- Side SFTP browser that follows the terminal's working directory
- Multi-execution mode that sends one command to several sessions
- Portable ini-based configuration and a plugin package manager

## Compatibility

Session types cover the common remote access protocols: SSH and SFTP on port 22, telnet on 23, RDP on 3389, VNC on 5900, XDMCP on UDP 177, plain FTP on 21, and direct COM-port connections. Each type has its own settings tab, and credentials can be stored per session or pulled from the running SSH agent.

X11 forwarding is the feature that separates MobaXterm from a plain terminal. The server side must allow it — `X11Forwarding yes` in `sshd_config` — and must have `xauth` installed, otherwise the channel opens and immediately closes with a forwarding error. Once the tunnel is up, `xeyes`, `xterm` or a full desktop session from a Linux host appear as ordinary windows, and clipboard sharing works in both directions through the X server.

Key handling follows PuTTY conventions: `.ppk` files import directly, OpenSSH keys are converted on first use, and the built-in agent can hold several keys for the session. Telnet and COM-port sessions have no encryption at all, which is worth remembering before typing a password into either. The Home edition limits how many sessions, tunnels and macros can be saved; the Professional build lifts those caps and adds a licence file that can be deployed with the archive.

## Troubleshooting

**`X11 forwarding request failed on channel 0`** — the server refused the forward. Check `X11Forwarding` in `sshd_config` and whether `xauth` is present on the remote host.

**`Cannot open display`** — the session was started without X11 forwarding, or `DISPLAY` was overwritten in a shell profile. Start the session from MobaXterm's own SSH entry rather than typing `ssh` inside a local shell.

**`Connection refused` on port 22** — the SSH daemon is not running, or a firewall drops the packet. Port 22 closed and port 22 filtered look identical in the client.

**`Remote host identification has changed`** — the host key was regenerated, usually after a reinstall or a rebuilt VM. Verify the new fingerprint out of band before deleting the old entry.

**`No supported authentication methods available`** — the server offers only key or keyboard-interactive and the session is set to password only. Match the authentication method in the session settings.

**`Server unexpectedly closed network connection`** — too many concurrent unauthenticated connections, or `MaxStartups` reached on a busy jump host. Retry after a pause.

**Terminal output full of escape codes** — the remote `TERM` value does not match the terminal type in the session. Set it to `xterm-256color`.

## Alternatives

- **PuTTY with Xming** — the classic pair, two installers and no shared session list.
- **Windows Terminal with the built-in OpenSSH client** — light and fast, but no X server and no SFTP pane.
- **Termius** — session sync across devices with a subscription for team features.
- **SecureCRT** — scriptable and locked down for regulated environments, commercial only.

## FAQ

**Is the Home edition really free for work?** — It is free for personal use. Business use is expected to be covered by a Professional licence, which also removes the saved-session and macro caps.

**Where does the portable build keep its settings?** — In `MobaXterm.ini` beside the executable. Moving the folder to another machine carries sessions, passwords and macros with it.

**Can the ini file live somewhere else?** — Yes. `MobaXterm.exe -i` takes a path to an ini file, which also allows one shared configuration on a network share.

**Does it work without administrator rights?** — Yes for SSH, SFTP and X11 sessions. Installing a local shell integration or writing to Program Files needs elevation.

**How are extra commands installed?** — Through the built-in package manager, which pulls from a MobaXterm repository into the local root and keeps the binaries across updates.

**Can several sessions receive the same command?** — Yes, multi-execution mode sends typed input to every selected tab at once, which is handy for a fleet of identical hosts.

## Disclaimer

The version, archive name and checksum above were taken from the published release and kept for offline reference. MobaXterm is developed by Mobatek; the name belongs to that company. This page is an independent index with no affiliation to Mobatek and implies no endorsement.
