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
| Mac (`.dmg`) | `gRDP.app` and the gRDP Microphone plug-in inside it are signed with an Apple Developer ID certificate, with the hardened runtime. |

gRDP has no Windows or Linux build yet. The Ubuntu port (see [Ubuntu](README.md#ubuntu-preview)) will
be listed here when it is released.

To see the signature on a Mac after installing:

```
codesign -dv --verbose=2 /Applications/gRDP.app
```

## Checking a download

Each release has a `SHA256SUMS` file listing the SHA-256 checksum of every build in it. Compare it
with the checksum of the file you downloaded:

```
shasum -a 256 a_grdp-<version>.dmg
```

If the checksum does not match the one in `SHA256SUMS`, do not open the file.

## What the builds contain

The builds hold gRDP and the open source software listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), and nothing else. The installer puts in place
only what the README lists under [Install on the Mac](README.md#install-on-the-mac): the app, its
background service and helpers, the RDP login in the System keychain, a private certificate and
the gRDP Microphone audio plug-in. The uninstaller removes them.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Reporting a problem

If you find a build that looks tampered with or a checksum that does not match, open an issue on
this repository.
