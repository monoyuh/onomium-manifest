# Manifest

OnomiumROM targets AOSP 11 (`android-11.0.0_r48`) for `willow` (Redmi Note 8T), with `ginkgo` compatibility where possible.

## Strategy
- Base: AOSP platform manifest (no GApps, no proprietary Google services).
- Device stack: bring in Xiaomi willow/ginkgo device, vendor, and OnomiumNEXT kernel trees via local manifest.
- Product: `vendor/onomium` provides minimal product, overlays, and profile hooks.

## Bootstrap
```bash
repo init -u https://android.googlesource.com/platform/manifest -b android-11.0.0_r48 --depth=1
mkdir -p .repo/local_manifests
cp manifest/onomium-willow.xml .repo/local_manifests/
repo sync -c --no-clone-bundle --no-tags -j$(nproc)
```

Device/vendor/kernel repos must be provided (private or forks). See `manifest/onomium-willow.xml` placeholders.
