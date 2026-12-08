# onomium-manifest

Repo manifests for [OnomiumROM](https://github.com/monoyuh/OnomiumROM).

| File | Target | Notes |
|------|--------|-------|
| `ginkgo.xml` | Redmi Note 8T (`ginkgo`) | Local manifest for LineageOS 18.1. Current. |
| `onomium-willow.xml` | Redmi Note 8 (`willow`) | Legacy bootstrap manifest. |

## Use (ginkgo)
```sh
repo init -u https://github.com/LineageOS/android -b lineage-18.1
mkdir -p .repo/local_manifests
cp ginkgo.xml .repo/local_manifests/
repo sync -j8 --force-sync
```

`ginkgo.xml` pulls the device trees, vendor makefiles, `OnomiumNEXT` kernel, and `onomium-vendor`
overlays. Blobs are extracted separately with the device-tree `extract-files.sh`
(see `android_vendor_xiaomi`).
