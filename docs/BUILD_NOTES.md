# DOS build notes — Xperia arc S (anzu)

## Historical source baseline

The intended baseline is Android 4.4 / CyanogenMod 11 with LegacyXperia device support. The LegacyXperia guide documents the `anzu` target for Xperia Arc / Arc S and uses the `cm-11.0` source branch with a LegacyXperia local manifest.

This is an archived Android build stack. Modern Linux distributions may not include the historical Java runtime, compiler versions, or 32-bit compatibility packages it expects. The source manifest and toolchain must be checked before treating any build as reproducible.

## Resource requirements

The historical guide estimates approximately 40 GB free disk space. This is a rough historical minimum, not a guarantee. A full checkout, intermediates, and output may need substantially more.

The user's Windows PC has 8 GB RAM and 40 GB free storage. That is borderline for a full Android build. Use low parallelism (for example `-j2`) and expect long build times; preferably use a Linux machine with more free disk and RAM.

Standard GitHub-hosted runners have insufficient disk for this workload. The workflow therefore targets a self-hosted Linux runner labelled `dos-build`.

## Before a real build

1. Confirm the runner has ample free space on the filesystem used for its temporary build directory.
2. Install and pin the compatible historical toolchain for the selected source revision.
3. Review the LegacyXperia manifest and all referenced projects.
4. Obtain matching proprietary blobs from a legally obtained stock firmware/device installation and follow the device tree's extraction instructions. Do not publish proprietary blobs.
5. Verify whether the phone's bootloader is actually unlocked. “Bootloader unlock allowed: Yes” only means unlocking is permitted.
6. Preserve a tested stock firmware restore package and recovery method before any device flashing.

## Flashing safety

A successful compile is not proof that a ROM is safe to flash. Verify the exact LT18i/anzu target, generated ZIP contents, boot image, partition layout, recovery compatibility, baseband requirements, and restore procedure. Never flash a build intended for another Xperia model.
