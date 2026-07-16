# liuqin postmarketOS — roadmap

Downstream port (SM8450 5.10 vendor kernel). Milestones, in order:

## 1. Environment ✅
- pmbootstrap 3.11.1 installed, pmaports cloned.

## 2. Device package (this repo) — in progress
- [x] `deviceinfo` (downstream, header-v2 boot img, std Qualcomm offsets, rootfs→super)
- [x] `APKBUILD`, `kernel-cmdline.conf`, `modules-initfs` scaffolds
- [ ] verify vendor **dtb name** (`deviceinfo_dtb`) from the kernel build output
- [ ] fill `modules-initfs` from the LineageOS `vendor_ramdisk/modules.load`
- [ ] `firmware-xiaomi-liuqin` package from the device's vendor blobs

## 3. Kernel package — pending (the real work)
- [ ] mirror `kernel/xiaomi/sm8450` to GitHub, pin `_commit` in the APKBUILD
- [ ] generate `config-xiaomi-liuqin.aarch64` from the vendor defconfig
- [ ] `pmbootstrap kconfig check xiaomi-liuqin` green (DEVTMPFS, CGROUPS,
      namespaces, DRM/KMS, VT, EXT4, …)
- [ ] kernel compiles under pmbootstrap cross-build

## 4. Build + image — pending
- [ ] `pmbootstrap install` (console UI first — no display dependency)
- [ ] boot.img + rootfs generated

## 5. Boot-to-shell ("it's alive") — pending
- [ ] flash boot + rootfs to `super`
- [ ] initramfs unlock / SSH / UART shell reachable
- [ ] triage no-boot with ramoops/last_kmsg or UART

## 6. Display / GPU / peripherals — pending (biggest risk)
- [ ] msm DRM/KMS up on the m81 dual-DSI + DSC panel (hardest single item)
- [ ] Adreno 730 via freedreno → native Wayland (Phosh / Plasma Mobile)
- [ ] touch, wifi/bt, sensors, keyboard/pen, audio, charging

## Known risks
- Dual-DSI + DSC panel bring-up on a downstream kernel outside Android's HAL.
- Downstream kernel cmdline / initramfs assumptions vs Android init.
- A/B + AVB: may need `--disable-verity --disable-verification` on vbmeta.
