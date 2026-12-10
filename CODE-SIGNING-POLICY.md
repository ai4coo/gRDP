# Code signing policy

This page says how gRDP builds are signed and how to check that a download is the one we
published.

## Who builds and publishes

gRDP is made by Take Two Partners, LLC. Every build is made from our own source on our own
computers and uploaded by us to this repository's [Releases](../../releases). There is no hosted
build service. Builds published anywhere else are not ours.

## How each build is signed

| Build | Signature |
|---|---|
| Mac (`.dmg` with the `.pkg` on it) | The disk image is signed with an Apple Developer ID Application certificate, notarized by Apple and stapled. The installer package on it is signed with an Apple Developer ID Installer certificate, notarized by Apple and stapled. `gRDP.app` and the gRDP Microphone plug-in inside it are signed with an Apple Developer ID Application certificate, with the hardened runtime. |
| Ubuntu (`.deb`, preview) | Not signed. Check it against `SHA256SUMS` (below) before installing. |
| Windows (`.zip` holding the `.msi`, beta) | Not signed yet: an unsigned beta. Windows SmartScreen says it is from an unknown publisher. Check it against `SHA256SUMS` (below) before installing. |

To see the package's signature before installing, and the app's after:

```
spctl --assess --type open --context context:primary-signature -vv gRDP-<version>.dmg
pkgutil --check-signature gRDP-<version>.pkg
```

```
codesign -dv --verbose=2 /Applications/gRDP.app
```

## Checking a download

Each release has a `SHA256SUMS` file listing the SHA-256 checksum of every build in it. Compare it
with the checksum of the file you downloaded:

```
shasum -a 256 gRDP-<version>.dmg
```

On Ubuntu:

```
sha256sum grdp_<version>_amd64.deb
```

On Windows, in PowerShell:

```
Get-FileHash gRDP-<version>-win-x64.zip -Algorithm SHA256
```

If the checksum does not match the one in `SHA256SUMS`, do not open the file.

## What the builds contain

The builds hold gRDP and the open source software listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), and nothing else. The installer puts in place
only what the README lists under [Install on the Mac](README.md#install-on-the-mac): the app, its
background service and helpers, the RDP login in the System keychain, a private certificate and
the gRDP Microphone audio plug-in. The uninstaller removes them.

The Ubuntu package puts in place what the README lists under
[Ubuntu (preview)](README.md#ubuntu-preview): the program, its service and its settings folder.
The Windows installer puts in place what the README lists under
[Windows (preview)](README.md#windows-preview): the program and its two scripts in
`C:\Program Files\gRDP`, the gRDP and gRDP Launcher services, a firewall rule for the gRDP service
and a private certificate; it also holds a small helper from the WiX Toolset that runs those
scripts during setup. Removing gRDP takes them away again.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Reporting a problem

If you find a build that looks tampered with or a checksum that does not match, open an issue on
this repository.
