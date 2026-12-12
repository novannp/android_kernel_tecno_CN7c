# Kernel Source for TECNO CN7c

Kernel source for **TECNO CAMON 50 Pro 5G / CAMON 50 Ultra 5G (CN7c, MediaTek MT6878 / Dimensity 7400)**.

## Version

```
6.1.157-android14-11-ga8b0b542991e-ab15601211
```

This is an exact snapshot of commit `a8b0b542991e` from the `android14-6.1` branch of [AOSP kernel/common](https://android.googlesource.com/kernel/common/).

## Why this is the correct kernel source for CN7c

CN7c is a **GKI 2.0** device — its core kernel is not made by Transsion, it's Google's official prebuilt. Verified mathematically:

```
SHA256 kernel from CN7c stock boot.img : aeef6f85b25a04d20b0d9bf22ece6b2e3a7f9e3a4b16b2ae375f8540f3163f4d
SHA256 official Google GKI (ab15601211): aeef6f85b25a04d20b0d9bf22ece6b2e3a7f9e3a4b16b2ae375f8540f3163f4d
```

**Bit-identical** — the stock kernel is completely unmodified from upstream GKI.

## What is NOT in here

Per the GKI architecture, device-specific code (touchscreen, fingerprint, camera, charger, etc.) is **not part of the core kernel** — those are separate vendor modules in `vendor_dlkm`/`odm_dlkm`, for which Transsion has never released source. Fortunately the stock modules keep working as long as the GKI version (`android14-11`) is preserved when building a custom kernel.

## Building

Builds use Bazel/Kleaf (requires Linux, plenty of RAM, and patience):

```bash
# full sync via the official kernel manifest:
repo init -u https://android.googlesource.com/kernel/manifest -b android14-6.1
repo sync
tools/bazel run //common:kernel_aarch64_dist
```

Or compile directly from this tree with clang r487747c (Android LLVM 17.0.2) using `gki_defconfig` plus the stock `ext_config/` fragments.

After building, repack the stock `boot.img` replacing the kernel with your build (using `mkbootimg`/`unpack_bootimg.py`).

## References

- Upstream: https://android.googlesource.com/kernel/common/+/refs/heads/android14-6.1
- Exact commit: https://android.googlesource.com/kernel/common/+/a8b0b542991e
- Google CI prebuilt: https://ci.android.com/builds/submitted/15601211/kernel_aarch64/latest
- crDroid device tree: https://github.com/novannp/android_device_tecno_CN7c

## License

The Linux kernel is licensed under GPLv2. See `COPYING` in this tree.
