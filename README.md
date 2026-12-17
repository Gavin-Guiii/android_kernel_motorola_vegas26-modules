# Out-of-tree kernel modules for the Moto G Power 2026 (vegas26)

MediaTek and Motorola kernel modules for `kernel/motorola/vegas26`, from
firmware `W1WEOS36.48-22-3-3-4-7`. Each directory was imported unmodified
from Motorola's GitHub at tag `MMI-W1WEOS36.48-22-3-3-4-7`; later commits
fix paths and build issues.

| Directory | Source (github.com/MotorolaMobilityLLC/...) |
|---|---|
| `connectivity/bt/linux_v2` | `vendor-mediatek-kernel_modules-connectivity-bt-linux_v2` |
| `connectivity/bt/mt66xx` | `vendor-mediatek-kernel_modules-connectivity-bt-mt66xx` |
| `connectivity/common` | `vendor-mediatek-kernel_modules-connectivity-common` |
| `connectivity/connfem` | `vendor-mediatek-kernel_modules-connectivity-connfem` |
| `connectivity/conninfra` | `vendor-mediatek-kernel_modules-connectivity-conninfra` |
| `connectivity/fmradio` | `vendor-mediatek-kernel_modules-connectivity-fmradio` |
| `connectivity/gps` | `vendor-mediatek-kernel_modules-connectivity-gps` |
| `connectivity/wlan/adaptor` | `vendor-mediatek-kernel_modules-connectivity-wlan-adaptor` |
| `connectivity/wlan/core/gen4m` | `vendor-mediatek-kernel_modules-connectivity-wlan-core-gen4m` |
| `gpu` | `vendor-mediatek-kernel_modules-gpu` |
| `hbt_driver_cus` | `vendor-mediatek-kernel_modules-hbt_driver_cus` |
| `motorola` | `motorola-kernel-modules` |

The exact source commits are in the import commit messages.

## Build

The modules are built by LineageOS `kernel.mk`. The list, order and flags
are in `BoardConfig.mk` of the device tree (`TARGET_KERNEL_EXT_MODULES`,
`TARGET_KERNEL_ADDITIONAL_FLAGS`). The empty top-level `Android.mk` keeps
the Android build out of the vendor makefiles.

Keep this repo in step with the kernel repo: after a kernel (GKI) update,
the modules may need fixes.

`fpsgo.ko` has no public source; the stock module is in the vendor repo.
