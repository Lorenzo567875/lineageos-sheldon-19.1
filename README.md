# LineageOS 19.1 for Sheldon

Device tree work for the Amazon Fire TV Stick (3rd gen), codename `sheldon`.
The intended target is LineageOS 19.1 with the Android TV product configuration.

## Status

**Not a working LineageOS 19.1 port and not stable.** This branch currently
contains the Sheldon LineageOS 18.1 / Android 11 device tree as a starting
point. It has not been adapted to Android 12L, built, booted, or tested on
hardware. Do not flash builds from this repository.

Porting still requires Android 12L build-system and device configuration
updates, compatible kernel and vendor components, and device testing. A
successful build alone would not establish stability.

The imported `BoardConfig.mk` also requests permissive SELinux. That setting
must not ship in a stable release; the policy needs to be ported and validated
with SELinux enforcing.

[`BUILDING.md`](BUILDING.md) and [`manifests/sheldon.xml`](manifests/sheldon.xml)
provide an unverified source-sync and first-build starting point. The current
tree is expected to need porting work before it builds against LineageOS 19.1.

## Source

The initial device-tree files are from
[`mt8695/android_device_amazon_sheldon`](https://github.com/mt8695/android_device_amazon_sheldon),
branch `lineage-18.1`, revision
[`fbad030d6d8f`](https://github.com/mt8695/android_device_amazon_sheldon/commit/fbad030d6d8f53630c1f6b813e12d012097da586).
The imported files retain their Apache-2.0 license and upstream notices.

This repository contains device configuration only; it does not include
LineageOS source, kernel source, or proprietary vendor blobs. Proprietary files
must be obtained from a device or firmware you are authorized to use.

## Device scope

The source tree identifies both `sheldon` and `sheldonp` in some device
assertions. This project targets the Fire TV Stick (3rd gen) (`sheldon`);
compatibility with the Fire TV Stick Lite (`sheldonp`) is unverified.
