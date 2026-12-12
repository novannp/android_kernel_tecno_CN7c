# Kernel Source for TECNO CN7c

Kernel source untuk **TECNO CAMON 50 Pro 5G / CAMON 50 Ultra 5G (CN7c, MediaTek MT6878 / Dimensity 7400)**.

## Versi

```
6.1.157-android14-11-ga8b0b542991e-ab15601211
```

Source ini adalah snapshot persis dari commit `a8b0b542991e` di branch `android14-6.1` milik [kernel/common AOSP](https://android.googlesource.com/kernel/common/).

## Kenapa ini valid sebagai kernel source CN7c?

CN7c adalah device **GKI 2.0** — kernel intinya bukan bikinan Transsion, melainkan prebuilt resmi Google. Sudah diverifikasi secara matematis:

```
SHA256 kernel dari boot.img stok CN7c : aeef6f85b25a04d20b0d9bf22ece6b2e3a7f9e3a4b16b2ae375f8540f3163f4d
SHA256 GKI resmi Google (ab15601211)  : aeef6f85b25a04d20b0d9bf22ece6b2e3a7f9e3a4b16b2ae375f8540f3163f4d
```

**Bit-identical** — kernel stok tidak dimodifikasi sama sekali dari GKI upstream.

## Yang TIDAK ada di sini

Sesuai arsitektur GKI, kode device-specific (touchscreen, fingerprint, kamera, charger, dsb) **bukan bagian kernel inti** — semuanya modul vendor terpisah di `vendor_dlkm`/`odm_dlkm` yang Transsion tidak pernah rilis source-nya. Untungnya modul stok tetap bisa dipakai selama GKI version (`android14-11`) dipertahankan saat build custom kernel.

## Build

Build menggunakan Bazel/Kleaf (butuh Linux, RAM besar, dan sabar):

```bash
# sync penuh lewat kernel manifest (cara resmi):
repo init -u https://android.googlesource.com/kernel/manifest -b android14-6.1
repo sync
tools/bazel run //common:kernel_aarch64_dist
```

Atau compile langsung dari tree ini dengan toolchain clang r487747c (Android LLVM 17.0.2) dan config GKI `gki_defconfig` + fragment `ext_config/` bawaan stok.

Setelah build, repack `boot.img` stok mengganti kernel dengan hasil build (pakai `mkbootimg`/`unpack_bootimg.py`).

## Referensi

- Upstream: https://android.googlesource.com/kernel/common/+/refs/heads/android14-6.1
- Commit persis: https://android.googlesource.com/kernel/common/+/a8b0b542991e
- Prebuilt Google CI: https://ci.android.com/builds/submitted/15601211/kernel_aarch64/latest
- Device tree crDroid CN7c: https://github.com/novannp/android_device_tecno_CN7c

## Lisensi

Linux kernel dilisensikan di bawah GPLv2. Lihat file `COPYING` di tree.
