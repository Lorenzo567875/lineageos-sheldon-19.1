# First build attempt

This is a source-sync recipe, not a verified build guide. The device tree is
still based on LineageOS 18.1 / Android 11 and has not yet been ported to
LineageOS 19.1 / Android 12L. Expect build failures; do not flash an image
produced from this tree.

## Build host

Use a 64-bit Linux system. Plan for about 300 GB of free disk and at least
16 GB of RAM for a full Android source checkout and build. These are estimates;
requirements vary with the source tree and build configuration.

Install the packages listed in the LineageOS build instructions for Android
12L, plus the `repo` tool.

## Sync source

```sh
mkdir -p ~/lineage-sheldon
cd ~/lineage-sheldon
repo init -u https://github.com/LineageOS/android.git -b lineage-19.1 --git-lfs
mkdir -p .repo/local_manifests
cp /path/to/lineageos-sheldon-19.1/manifests/sheldon.xml \
    .repo/local_manifests/sheldon.xml
repo sync -c -j8
```

The manifest pins the public MT8695 kernel source and legacy Mediatek policy
source to commits, and tracks this repository's `lineage-19.1` branch. The
policy project has no LineageOS 19.1 branch; it is included only to satisfy the
Android 11 base tree and still needs Android 12L policy review. The manifest
does not fetch proprietary vendor files.

## Vendor files and build

Obtain the proprietary files from a device or firmware you are authorized to
use. With the device connected and ADB access available, the imported
LineageOS extraction script can be run from the source root:

```sh
./device/amazon/sheldon/extract-files.sh
```

Then try a userdebug build:

```sh
source build/envsetup.sh
lunch lineage_sheldon-userdebug
m bacon
```

The product configuration and extraction list came from the Android 11 tree.
Fix build errors in the port before considering any image for device testing.
Never treat a successful compile as proof that an image is safe or stable.
