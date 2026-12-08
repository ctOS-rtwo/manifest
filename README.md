# Motorola Edge 40 Pro (rtwo) VoltageOS Local Manifest

## Sync

```bash
repo init -u https://github.com/VoltageOS/manifest.git -b 17 --git-lfs
rm -rf .repo/local_manifests
git clone https://github.com/ctOS-rtwo/manifest.git -b vos-17.0 .repo/local_manifests
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags --optimized-fetch --prune
```

## Build

```bash
source build/envsetup.sh
brunch rtwo
```
