# liuqin_postmarketOS

**WIP** postmarketOS port for the **Xiaomi Pad 6 Pro** (codename `liuqin`,
SoC: Qualcomm **SM8475** / Snapdragon 8+ Gen 1, Adreno 730, 11" 2880×1800
dual-DSI + DSC "m81" panel).

This is a **downstream** port: it reuses the SM8450 5.10 vendor GKI kernel from
the LineageOS build (`kernel/xiaomi/sm8450`) rather than mainline Linux, because
**no `linux-postmarketos-qcom-sm8450` mainline kernel exists in pmaports** (the
sibling Xiaomi Pad 6 `pipa` port rides the well-mainlined SM8250 — a different,
far-better-supported SoC, so its port is not a template we can fork).

## Layout

This repo is a **pmaports overlay**. Drop it on top of a pmaports checkout:

```
device/testing/device-xiaomi-liuqin/    # device package (deviceinfo, boot img, cmdline)
device/testing/linux-xiaomi-liuqin/     # downstream kernel package (from sm8450 vendor tree)
```

Copy (or symlink) those two folders into your pmaports clone, then:

```sh
pmbootstrap init          # device: xiaomi-liuqin
pmbootstrap build device-xiaomi-liuqin linux-xiaomi-liuqin
pmbootstrap install
pmbootstrap flasher flash_rootfs
pmbootstrap flasher boot   # or flash_kernel
```

## Status

Early scaffolding — **does not build yet.** See `ROADMAP.md` for the milestone
plan and the open TODOs (kernel source mirror + commit pin, kernel config
generation + `kconfig check`, dtb name, firmware package, display bring-up).

## Boot geometry (from the LineageOS BoardConfig)

| | |
|---|---|
| arch | aarch64 |
| kernel base | `0x00000000` |
| pagesize | `4096` |
| stock boot header | v4 (split vendor_boot) → pmOS regenerates header v2 |
| partitioning | A/B, dynamic partitions (`super` = 9.12 GB), UFS 4096 sector |
| rootfs target | whole `super` partition |

Not a Xiaomi/postmarketOS official project. Personal port mirror.
