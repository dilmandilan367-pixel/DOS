# DOS — Dilan OS

Android 4.4 KitKat-based custom ROM project for the Sony Ericsson Xperia arc S (LT18i), codename `anzu`.

> **Status: scaffold only.** This repository does not yet contain a complete ROM, verified kernel, proprietary vendor blobs, or a flashable image.

## Target

- Device: Sony Ericsson Xperia arc S
- Model: LT18i
- Codename: `anzu`
- Planned base: CyanogenMod 11 / Android 4.4
- Hardware: Qualcomm Snapdragon S2, Adreno 205, 512 MB RAM

## Build strategy

This project uses GitHub Actions as an orchestrator and expects a Linux self-hosted runner labelled `dos-build`.

**Why not a standard GitHub-hosted runner?** Standard runners provide about 14 GB SSD, which is too small for a full legacy Android source checkout and build output. The historical LegacyXperia guide estimates around 40 GB free storage. Your current PC has 8 GB RAM and 40 GB free, which is borderline; more disk space and RAM are strongly recommended.

## Initial setup

1. Add the repository files from this scaffold.
2. Configure a Linux self-hosted GitHub Actions runner with labels `self-hosted`, `Linux`, `X64`, and `dos-build`.
3. Read [build notes](docs/BUILD_NOTES.md).
4. Open **Actions → DOS Android 4.4 build → Run workflow**. Keep `build_rom` disabled for the first run.
5. Do not flash any output until the ROM, boot image, recovery route, and exact device compatibility are verified.

## Upstream references

- [LegacyXperia anzu device tree](https://github.com/LegacyXperia/android_device_semc_anzu)
- [LegacyXperia build guide](https://github.com/LegacyXperia/Wiki/wiki/Building-LX-from-source)
- [LegacyXperia CM11 local manifests](https://github.com/LegacyXperia/local_manifests/tree/cm-11.0)

All upstream code remains subject to its own license and notices. Do not commit proprietary firmware blobs to a public repository.
