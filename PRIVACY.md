# Privacy

gRDP runs on your own Mac. It has no account, no sign-in with us, no ads, no analytics and no
usage reports. It does not check for updates and does not connect to any server of ours or
anyone else's. Nothing leaves the Mac except over the Remote Desktop connection you make to it.

## What goes over the network

- **gRDP waits for Remote Desktop (RDP) connections** on the port you chose at install (3389 unless
  you picked another). It does not reach out to other computers itself.
- **Who can connect:** only someone who knows the RDP user name and password you set, and, if you
  chose **LAN only** or **Tailscale only** under Allowed networks, only from those addresses. Other
  connections are closed before they can try to sign in.
- **Encryption:** the connection is encrypted (TLS) with a private certificate gRDP makes on your
  Mac at install.
- **What the connected PC gets:** the Mac's screen and sound, and what you copy on the Mac (text,
  pictures and files) while copy and paste is in use. What the PC sends: keyboard, mouse, its own
  copies, and its microphone when it shares one.
- **Tailscale:** the menu shows the Mac's Tailscale address by reading the Mac's own network
  settings. gRDP does not talk to Tailscale.

## What stays on your Mac

- **The RDP login** (user name and password) in the System keychain, readable only by gRDP.
- **Settings and the connection certificate** in `/Library/Application Support/grdp`.
- **Logs** in `/Library/Logs/grdp` and in each account's `~/Library/Logs/grdp`. They record
  connections, including the address of each computer that connects or is turned away, and
  changes to settings. They never hold the RDP password, what you type or what you copy.

The uninstaller removes all of these.

## On Ubuntu (preview)

The Ubuntu package works the same way on the network: it waits for RDP connections on its port,
encrypts them with TLS and reaches out to no server. The RDP login is sealed as a systemd
credential in `/etc/grdp`, the settings and certificate are in `/var/lib/grdp`, and its logs go to
the system journal. `sudo apt remove grdp` removes them.

## macOS permissions

gRDP asks for **Screen & System Audio Recording** (to send the screen and sound) and **Device
Control and Data Access** (so the PC's keyboard and mouse work on the Mac). It installs a small
audio plug-in, **gRDP Microphone**, which carries the PC's microphone to apps on the Mac and
sends nothing anywhere.

## Changes

If a later version changes any of this, this page will say so with that release. This page was
updated for 0.2.4, the first release with the Ubuntu preview package.

Questions: open an issue on this repository.
