# Motorola Edge 40 Pro (rtwo) LineageOS 23.2 Local Manifest

## Sync

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs
rm -rf .repo/local_manifests
git clone https://github.com/ctOS-rtwo/manifest.git -b lineage-23.2 .repo/local_manifests
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags --optimized-fetch --prune
```

## Build

```bash
source build/envsetup.sh
brunch rtwo
```
