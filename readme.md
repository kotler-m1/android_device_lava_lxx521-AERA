# AERA Recovery Device Tree - Lava Play Ultra 5G (`lxx521`)

> **Status: Paused (On Hold)** — Development on this branch is paused until upstream [AERA Recovery](https://github.com/AERA-Recovery) adds official MediaTek support for Wi-Fi, audio, and mobile data. The tree is kept up to date as a clean baseline so work can resume later.

---

## Device Specifications

| Field | Value |
| :--- | :--- |
| **Model** | LAVA LXX521 (Lava Play Ultra 5G) |
| **Codename** | `lxx521` |
| **SoC / Platform** | MediaTek Dimensity 7300 (`mt6878`) |
| **Launch Android / API** | Android 15 (`PRODUCT_SHIPPING_API_LEVEL := 35`) |
| **Partition Scheme** | Virtual A/B (`AB_OTA` / `vendor_boot` recovery) |
| **Boot Header Version** | `4` |
| **`vendor_boot` Partition Size** | `67108864` bytes (64 MiB) |
| **Prebuilt Stock Ramdisk** | `prebuilt/stock_ramdisk.cpio.lz4` (~28 MB) |
| **Ramdisk Compression** | LZ4 (`BOARD_RAMDISK_USE_LZ4 := true`) |
| **TEE / KeyMint / Gatekeeper** | TrustKernel TEE + KeyMint 3.0 AIDL + Gatekeeper AIDL |
| **WLAN Chipset / Driver** | MediaTek CONNAC2X / `gen4m` (`wlan_drv_gen4m_6878.ko`, MT6631 A-die `0x6631`) |
| **WLAN NVRAM Prop** | `vendor.service.wifi_nvram` (`/vendor/etc/wifi/nvram/`) |
| **Target Manifest** | `AERA-Recovery/android_manifest` (`aera-16.0`) |

---

## What Has Been Implemented

This branch (`AERA-16.0` on `android_device_lava_lxx521-AERA`) was migrated from `OFox-16.0` and adapted to AERA Recovery's `aera-16.0` source contract:

- **AERA Build Configuration**
  - Added `aera_lxx521.mk` (`AERA_MAINTAINER := Kotler`, UI metrics `2400px` / `48px` status bar / `48px` indents, `AERA_ENABLE_ALL_PARTITION_TOOLS := 1`, `AERA_NO_RELOAD_AFTER_DECRYPTION := 1`, `AERA_NO_TREBLE_COMPATIBILITY_CHECK := 1`, `AERA_USE_LZ4_COMPRESSION := 1`, `AERA_ENABLE_WLAN := 1`).
  - Replaced `vendorsetup.sh` with AERA-only exports (`AERA_AB_DEVICE=1`, `AERA_VIRTUAL_AB_DEVICE=1`, `AERA_BUILD_STATUS=Unofficial`, `AERA_BUILD_TYPE=Beta`, `AERA_VANILLA_BUILD=1`, `AERA_SETTINGS_ROOT_DIRECTORY=/data/recovery`, `AERA_ENABLE_ROOT_MANAGER=0`, etc.).
  - Updated `AndroidProducts.mk` and included `device/lava/lxx521/aera_lxx521.mk` in `twrp_lxx521.mk`.
  - Removed leftover `OF_MAINTAINER` entries from `BoardConfig.mk` and kept the `vendor_boot` size-reduction flags (`TW_EXTRA_LANGUAGES :=`, `TW_INCLUDE_NTFS_3G :=`, `TW_EXCLUDE_TZDATA := true`, `TW_EXCLUDE_LPDUMP := true`).
- **MediaTek `mt6878` Wi-Fi Skeleton (Untested on Device)**
  - Added `recovery/root/init.recovery.wifi.rc` aligned with AERA's verified `bootable/recovery/wlan.cpp` contract:
    - Triggers on `on property:sys.aera.wlan.up=1` and resets `setprop sys.aera.wlan.up 0` so toggles re-fire.
    - Loads `connadp`, `connfem`, `conninfra`, `wmt_chrdev_wifi_connac2`, `cfg80211`, and `wlan_drv_gen4m_6878.ko` from `/vendor/lib/modules/` (no `.ko` blobs bundled inside `vendor_boot.img`).
    - Enables `/dev/wmtWifi` and starts `wpa_supplicant` using `/vendor/etc/wifi/wpa_supplicant.conf` and control socket dir `/tmp/recovery/sockets`.
  - Added `recovery/root/system/etc/wifi/wpa_supplicant.conf` and `recovery/root/system/etc/dhcpcd-6.8.2/dhcpcd.conf`.
- **Source & Patch Compatibility Verification (GitHub Codespace)**
  - Verified directly against a full synced `aera-16.0` tree (`~75 GB`):
    - `patches/0002-lxx521-prebuilt-vendor-ramdisk-fox16.patch` — **applies cleanly** to `build/make`.
    - `patches/0001-lxx521-trustkernel-early-decrypt-fox16.patch` — **applies cleanly** to `bootable/recovery`.
    - `external/wpa_supplicant_8/Android.bp` — present in `aera-16.0`.
- **CI Workflow**
  - Prepared `AERA-Builder.yml` (`aera-16.0`, JDK 21, `24 GB` swap, `vm.swappiness=60`, `AERA_BUILD_DEVICE` exported before `source build/envsetup.sh`, `lunch twrp_lxx521-bp2a-eng`, failure ramdisk size diagnostics).

---

## Why Development Is Paused & Compatibility Issues

Currently, **all officially supported devices on [AERA Downloads](https://aera-recovery.com/downloads) are Qualcomm devices**. No official MediaTek port exists yet, so bringing up AERA's headline features on `lxx521` (`mt6878`) runs into platform gaps that are best solved once upstream AERA adds MediaTek support:

1. **Mobile Data (Qualcomm-only providers)**
   - AERA's UI communicates cleanly over a pluggable IPC interface (`/dev/socket/aera-cellular`, `/tmp/aera-cellular/status.json`, `/tmp/aera-cellular-operation.lock`) backed by `/system/bin/aera-cellular-provider`.
   - However, `vendor/recovery/AERA_A16.sh` currently packages Qualcomm-specific daemons (`aera-cellular-provider`, `aera-mobile-rmtfs`, `aera-mobile-tftp`).
   - There is no MediaTek backend for `ccci_md_all`, `ccci_dpmaif`, `ccci_ccif`, `ccmni`, NVRAM, or MediaTek RIL. Consequently, `AERA_ENABLE_MOBILE_DATA` is left disabled (`0`).

2. **Speaker Audio (No MediaTek bridge)**
   - AERA routes sound (e.g., WebKit browser and RetroArch) through a device-provided *"protected speaker bridge"* rather than a global build flag.
   - Existing implementations (such as `peridot`'s `audio/`) target Qualcomm audio stacks; no MediaTek `mt6878` (`snd_soc_mt6878_afe` / `snd_soc_mt6369`) bridge exists yet.

3. **Wi-Fi (`mt6878` `gen4m` / `connac2x`)**
   - Unlike Qualcomm trees (which use `qca_cld/qca6750/wlan_mac.bin` provisioned by `aera_peridot_wlan_mac.c`), MediaTek `mt6878` relies on `wlan_drv_gen4m_6878.ko` (~4.5 MB), `cfg80211.ko` (~1.1 MB), `conninfra.ko` (~975 KB), `wmt_chrdev_wifi_connac2.ko`, `conninfra_loader`, MT6631 firmware, and `/vendor/etc/wifi/nvram/`.
   - `wlan_drv_gen4m_6878` and `mddp` also show module dependencies on `ccci_md_all`, which has not yet been tested in recovery userspace on `lxx521`.

4. **Strict 64 MiB `vendor_boot.img` Headroom**
   - `prebuilt/stock_ramdisk.cpio.lz4` alone uses ~28 MB of the `67108864`-byte partition.
   - Fitting AERA's recovery runtime alongside stock vendor ramdisk, WLAN tools, and any future audio/cellular daemons leaves very tight headroom.


---

## Related Branches

- **Active working OrangeFox trees:** `OFox-12.1` (working daily driver), `OFox-16.0`, and `OFox-14.1` are in beta.
- **AERA Recovery Project:** [aera-recovery.com](https://aera-recovery.com/) · [GitHub](https://github.com/AERA-Recovery)