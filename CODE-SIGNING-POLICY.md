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
| Mac (`.pkg`) | The installer package is signed with an Apple Developer ID Installer certificate, notarized by Apple and stapled. `gRDP.app` and the gRDP Microphone plug-in inside it are signed with an Apple Developer ID Application certificate, with the hardened runtime. |
| Ubuntu preview (`.deb`) | Not signed. Install it with `sudo apt install ./grdp_<version>_amd64.deb`. |

gRDP has no Windows build. The Ubuntu package is an early test build (see
[Ubuntu](README.md#ubuntu-preview)).

To see the package's signature before installing, and the app's after:

```
pkgutil --check-signature a_grdp-<version>.pkg
```

```
codesign -dv --verbose=2 /Applications/gRDP.app
```

## Checking a download

Each release has a `SHA256SUMS` file listing the SHA-256 checksum of every build in it. Compare it
with the checksum of the file you downloaded:

```
shasum -a 256 a_grdp-<version>.pkg
```

On Ubuntu:

```
sha256sum grdp_<version>_amd64.deb
```

If the checksum does not match the one in `SHA256SUMS`, do not open the file.

## What the builds contain

The builds hold gRDP and the open source software listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), and nothing else. The installer puts in place
only what the README lists under [Install on the Mac](README.md#install-on-the-mac): the app, its
background service and helpers, the RDP login in the System keychain, a private certificate and
the gRDP Microphone audio plug-in. The uninstaller removes them.

The Ubuntu package puts in place the program in `/usr/lib/grdp`, a limited account `_a_grdp`,
its system and user services, a private certificate and the RDP login in `/var/lib/grdp` and
`/etc/grdp`, a D-Bus policy that lets it ask GDM for login screens, and a polkit rule that lets
it keep the computer awake. `sudo apt remove grdp` removes them.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Reporting a problem

If you find a build that looks tampered with or a checksum that does not match, open an issue on
this repository.
