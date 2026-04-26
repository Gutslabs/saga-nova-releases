# Saga Nova — Releases

This repository hosts published installers and the auto-update manifest for Saga Nova.

The application source code is maintained privately. Releases here are published automatically by the build pipeline whenever a new version ships.

## Contents per release

- `Saga.Nova_<version>_x64-setup.exe` — Windows NSIS installer (recommended, per-user install)
- `Saga.Nova_<version>_x64_tr-TR.msi` — Windows MSI installer (system-wide, Turkish)
- `latest.json` — Auto-update manifest consumed by the in-app updater

## Download

[Latest release](https://github.com/Gutslabs/saga-nova-releases/releases/latest)

## Auto-update

Saga Nova v0.9.6 and newer check this repository on startup. When a newer version is published, users see an in-app banner; clicking *Update* downloads the signed installer and restarts the app automatically.

All update artifacts are signed with Ed25519. Signatures are verified client-side before installation; tampered binaries are rejected.

## Issues and support

This repository is for distribution only. Please report issues through the official Saga Yazılım support channel.

## License

Proprietary. © Saga Yazılım. All rights reserved.
