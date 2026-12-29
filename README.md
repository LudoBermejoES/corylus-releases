# Corylus — public release distribution

This repository is **public on purpose**: it hosts the built, signed Corylus
installers and the manifests that the in-app auto-updater reads. The
application source lives in the private `corylus` repository, which includes
this repo as a git submodule at `releases/`.

## How the auto-updater uses this repo

Each platform has its own manifest, in three channels:

| Channel      | Manifest                                   | `platforms` key         |
| ------------ | ------------------------------------------ | ----------------------- |
| Stable       | `latest-<target>-<arch>.json`              | `<target>-<arch>`       |
| Beta         | `latest-experimental-<target>-<arch>.json` | `experimental-<target>` |
| Experimental | `latest-next-<target>-<arch>.json`         | `next-<target>`         |

Beta's file says `experimental` because older copies of Corylus only read that
name. A copy on the stable channel (the default) reads only the stable
manifest. A copy on Beta reads the beta manifest, then the stable one. A copy
on Experimental reads its own, then beta, then stable.

The app asks the Corylus domain first and this repo second:

```
https://corylus.ludobermejo.es/latest-{{target}}-{{arch}}.json
https://raw.githubusercontent.com/LudoBermejoES/corylus-releases/main/latest-{{target}}-{{arch}}.json
```

Each manifest gives the version, release notes, and the download URL of the
installer with its minisign `signature`. The app downloads the installer and
verifies the signature against the public key baked into `tauri.conf.json`
before applying the update. Only artifacts signed with the project key are
accepted, on any channel. A build promoted from beta to stable is
the same file with the same signature.

`latest.json` is the legacy flat manifest, kept as a migration bridge for
copies released before the per-platform manifests. It is stable-only.

## Contents

- `latest-<target>-<arch>.json` — stable manifest, one per platform
- `latest-experimental-<target>-<arch>.json` — beta manifest, one per platform
- `latest-next-<target>-<arch>.json` — experimental manifest, one per platform
- `latest.json` — legacy flat manifest (bridge)
- `Corylus_<version>_x64-setup.exe` (+ `.sig`) — Windows NSIS installer
- `Corylus_<version>_aarch64.app.tar.gz` (+ `.sig`) — macOS updater payload
- `Corylus_<version>_aarch64.dmg` — macOS installer for manual download

## Publishing a new version

See `doc/RELEASING.md` in the private `corylus` repo. In short: build a signed
installer, copy it (+ `.sig`) here, run `scripts/publish-release.sh` to write
that platform's manifest for the channel (or `promote` a beta to stable), and push `main`. The raw URLs above always resolve to the
newest committed manifests; the domain copy follows on the next site rebuild.
