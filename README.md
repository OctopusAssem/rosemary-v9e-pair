# rosemary-v9e-pair

Matched **kernel + SystemUI manager** pairs for Redmi Note 10S (rosemary) MIUI 14 / A13.

## Current recommended: `v9f-bakasu-v1.0.0`

| File | Role |
|------|------|
| `rosemary-miui_a13-v9f-AnyKernel3.zip` | Kernel — BakaSU **v1.0.0** (driver **35341** / UAPI **7**) + SUSFS 2.4.0 |
| `systemui-manager-bakasu-v1.0.0-spoofed-v2only.apk` | Manager — SystemUI spoof, versionName **v1.0.0**, versionCode **35341**, cert `eac9123b`, v2-only |

**Release:** https://github.com/OctopusAssem/rosemary-v9e-pair/releases/tag/v9f-bakasu-v1.0.0

### Install
1. Flash the zip in recovery (AnyKernel3).
2. Install the APK (uninstall old SystemUI manager first if needed).
3. Keep `su_compat=1`, `sulog=0`, `adb_root=0`. Do not wipe `/data/adb/ksu/` SUSFS configs.

### Also available
- **v9e-bakasu-v1.0.0** — old **v9e** kernel (driver 35262 / UAPI 6) + same BakaSU v1.0.0 manager (UAPI mismatch — use only for rollback of kernel)
- **v9e** — v9e kernel + manager 35262 (full rollback)

### Build notes (v9f)
- Branch `v9f` on `OctopusAssem/NonGKI_Kernel_Build_2nd`
- Pin BakaSU `5a0e8dd6` (tag v1.0.0)
- Non-O_CLOEXEC manager driver fd, real seccomp Filter on manager, cert eac9123b
- SUSFS 2.4.0 stubs for missing sus-path UID filter APIs
- CI run: https://github.com/OctopusAssem/NonGKI_Kernel_Build_2nd/actions/runs/52514627233
