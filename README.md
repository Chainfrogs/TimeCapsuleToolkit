# Time Capsule Toolkit

![license MIT](https://img.shields.io/badge/license-MIT-blue) ![platform Windows](https://img.shields.io/badge/platform-Windows-lightgrey) ![python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)

> Unofficial community project. Not affiliated with or endorsed by Apple. AirPort, Time Capsule and AirPort Utility are Apple trademarks. Provided as is, with no warranty: changing settings or files on the unit can make it unreachable, so take a Config backup first. Only use it on devices you own.

A Windows desktop app (Python + tkinter) for an old Apple AirPort / Time Capsule, built around a 2009 Time Capsule 1TB with SSH enabled on a rooted unit.

## Run it

1. Install Python 3.10+ from python.org. On the first installer screen tick **Add python.exe to PATH** and keep **py launcher** ticked.
2. Double-click `run.bat`. The first run creates a virtual environment and installs the requirements. It tries `py` and falls back to `python`.
3. Optional: `build.bat` makes a single `dist\TimeCapsuleToolkit.exe`.

## Installer

- **Locally:** install [Inno Setup 6](https://jrsoftware.org/isinfo.php), then run `build_installer.bat`. It builds the exe, then `installer.iss`, and writes `dist\TimeCapsuleToolkit-Setup-<version>.exe`. It installs per user (no admin needed; the dialog lets you choose all users), adds Start menu/desktop shortcuts, and the uninstaller also removes the scheduled backup task.
- **On GitHub:** `.github/workflows/build.yml` runs the tests, builds the exe and installer, and writes SHA256SUMS. Push a tag such as `v2.1.0` (must equal `__version__` in `version.py`) and it attaches the files to a Release.
- The installer is unsigned, so Windows SmartScreen will warn. The installer script and workflow were not run on Windows by me; expect to fix small things on first try.
- **No auto-update by design.** `version.py` holds `__version__`; your GitHub update check can compare it with the latest release tag.

## Layout

| Group | Tabs |
|---|---|
| **Network** | Devices, Latency monitor, Wi-Fi scanner, SSH tunnels |
| **Time Capsule** (needs SSH) | Status, Clients, Disk health, AirPort settings, Terminal, Device files |
| **Setup** (needs SSH) | Config backup, Boot script, Modern Samba |
| **PC and backup** | Windows share, Backup (robocopy), Versioned backup, Speed test |

Dark mode: tick the box in the top bar. It is remembered.

## What each new tab does

- **Clients**: ARP table plus DHCP leases when the firmware has a lease file; vendor names from a small built-in list, or load the full IEEE `oui.txt` for everything. Phones using "private Wi-Fi address" are labelled as such. Export to CSV.
- **Disk health**: reads df, mount and the kernel log for disk errors and gives OK / Warning / Problem. It cannot scan the surface, and the kernel log resets on reboot.
- **Config backup**: saves the unit's config folder (default `/mnt/Flash`) as a `.tar` plus a `.json` describing the unit. Restore verifies the archive, rejects unsafe paths, makes its own safety backup first and asks you to type RESTORE.
- **Boot script**: keeps your commands in a marked block of a startup script (default `/mnt/Flash/rc.local`) and leaves the rest of the file alone. A `.tc-bak` copy of the original is made once. Has run-now, remount read-write and reboot buttons.
- **Modern Samba (experimental)**: upload a Samba build you supply, generate `smb.conf` (SMB2/3 only), set the password, start/stop it, and start it at boot. See the notes below.
- **SSH tunnels**: local port forwarding, and a SOCKS5 proxy that exits through the Time Capsule's network (hostnames are resolved on the unit). Listens on 127.0.0.1 only unless you tick the box.
- **Versioned backup**: `current/` holds the latest copy, `versions/<date_time>/` holds every file a run replaced or removed. Works on a plain SMB share. Keep-last-N pruning, dry run, and a daily Windows scheduled task.
- **Speed test**: PC to share (write and read), and disk to disk on the unit with `dd`.
- **Wi-Fi scanner**: channel congestion around you and the best of channels 1, 6, 11 (and a 5 GHz suggestion). Works in any Windows language. Newer Windows needs Location turned on for scanning.

## Things you need to know before using the risky parts

- **Modern Samba needs a bundle from you.** It must be built for the unit's CPU and operating system (the Inspect button shows both) and packed as `.tar` or `.tar.gz` with `bin/`, `sbin/`, `lib/`. The app cannot supply one. Samba and the unit's built-in SMB service both use port 445, so the app stops the built-in one; AFP and Time Machine are not affected.
- **The boot script path is a default, not a guarantee.** Whether your firmware runs `/mnt/Flash/rc.local` at boot cannot be checked from here. Save, press Reboot unit, and look at the result. The same applies to the flash being read-only (use Remount read-write).
- **Take a Config backup before changing anything.** Restoring wrong files into the unit's flash can stop it booting.
- SSH is not enabled by this app. If port 22 shows closed on the Devices tab, enable it the way you did originally; it may not survive a reboot (the Boot script tab is meant to fix that).
- For a scheduled versioned backup, use a `\\server\share` path for the backup folder rather than a drive letter.

## AirPort settings tab (the AirPort Utility replacement, limited)

Apple's own protocol (ACP, port 5009) is not implemented; I could not get a trustworthy reference for its encryption. Instead the tab runs the unit's own `acp` command over SSH (`acp -q CODE` to read, `acp -q CODE=VALUE` to write). **Whether your 2009 firmware has `acp` is unknown**; press Probe first. Reads everything first, auto-saves a snapshot to `~/TimeCapsuleToolkit-backups`, confirms risky changes (network/lockout), verifies each write by reading it back, and can restore a snapshot. Only simple values (text, yes/no, numbers, IPs) are editable; the Wi-Fi block, port mappings and DHCP reservations are read-only. Secrets are masked. "Copy diagnostic report" gives output you can send me to extend support.

## Better SMB: TimeCapsuleSMB

[TimeCapsuleSMB](https://github.com/jamesyc/TimeCapsuleSMB) ships a prebuilt Samba 4 for Time Capsule Gen 1-4 (NetBSD 4). It needs Mac/Linux (WSL on Windows is unverified). On Gen 1-4 Samba does not start after reboot unless you re-run its activate step or flash its boot patch, so the Boot script tab will not fully solve that.

## Not implemented

- Network ACP, the AirPort Wi-Fi/port-mapping editors, and auto-update.

## SSH details

Old firmware only offers legacy crypto (diffie-hellman-group1-sha1, ssh-dss). The app enables these for its own connection only, which is why `paramiko` is pinned below version 4. Passwords are never written to disk. Settings and presets live in `%USERPROFILE%\.tcapsule_toolkit.json`.

## Tests

`python -m unittest test_toolkit test_integration` runs the unit tests and an end-to-end test against an in-process fake SSH server (uploads, downloads, boot script editing, config backup and restore, port forwarding, SOCKS). `test_gui.py` (run with `xvfb-run` on Linux) drives the real window under a virtual display. None of this was run against a real Time Capsule: command output on your firmware may need small adjustments.

## Download

Grab `TimeCapsuleToolkit-Setup-<version>.exe` from the Releases page. Check it against `SHA256SUMS`.

## Credits

- AirPort `acp` documentation: samuelthomas2774/airport wiki; x56/airpyrt-tools.
- Modern Samba for Gen 1-4: [TimeCapsuleSMB](https://github.com/jamesyc/TimeCapsuleSMB) (separate project).

## License

MIT, see `LICENSE`.
