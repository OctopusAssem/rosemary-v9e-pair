# rosemary-v9e-pair

**Verified pair** for **Xiaomi Redmi Note 10S** (`rosemary` / `secret`) — MIUI 14 / Android 13.

This repository ships **only** the matched kernel + manager pair. Older white / System-Update / mismatched manager builds are **not** included.

## Contents (release `v9e`)

| File | Role |
|------|------|
| `rosemary-miui_a13-v9e-AnyKernel3.zip` | Non-GKI kernel — BakaSU driver **35262** (`7b65bde0`) + SUSFS + root-grant fix (no `O_CLOEXEC` on manager fd) |
| `systemui-manager-v9e-35262-spoofed-v2only.apk` | Spoofed **SystemUI** manager — package `com.miui.system.components`, label **SystemUI**, cert `eac9123b…`, APK Signature **v2-only**, `libksud`, dismiss checkbox for unofficial notice |

## Requirements

- Unlocked bootloader
- Redmi Note 10S on **MIUI 14 / Android 13** (rosemary)
- Custom recovery (e.g. PBRP / OrangeFox) **or** `anykernel` flash path you already use
- Kernel and manager **must** stay on driver **35262** together

## Install

1. **Backup** boot (and important data).
2. Flash `rosemary-miui_a13-v9e-AnyKernel3.zip` (AnyKernel3 / recovery).
3. Reboot to system.
4. Install the manager (upgrade in place if the previous SystemUI spoof used the same cert):

```bash
adb install -r systemui-manager-v9e-35262-spoofed-v2only.apk
```

5. Open **SystemUI** → grant root if prompted. If the unofficial LKM notice appears, enable **Do not show this again** and dismiss.
6. Confirm root + SUSFS as you normally do. Existing `/data/adb/ksu/` settings are kept.

## Verification (manager)

- Package: `com.miui.system.components`
- Label: `SystemUI`
- `versionCode`: `35262`
- Signing: v2 only (no v1)
- Certificate SHA-256: `eac9123b4d9093377df677052ab3a6ecea7d99d81a58d5cf8853998bc443050d`
- APK SHA-256: `0c911c3958eb77da2a0f2d17647d965a5a7224aa591396e6a928dedc1a5944cb`
- Kernel zip SHA-256: `a648ad5022e2d81112c93633487d2910d67574e3d2405006adc19131eb07a826`

## What was removed

- White / default **System Update** manager builds
- Older spoofed managers with different driver IDs (35187 / 35194 / …)
- Super-manager APKs that are **not** SystemUI-packaged

Use **this pair only**. Mixing kernels and managers across driver versions breaks root grant.

## Credits

- BakaSU / ReSukiSU upstream
- SUSFS
- Device maintainers for rosemary

## Disclaimer

Flash at your own risk. Unofficial root can void warranty and may trip banking / integrity checks if misconfigured. This project aims at a hidden SystemUI manager + SUSFS stack; results depend on your modules and setup.

## License

Kernel and manager binaries follow their upstream licenses. Packaging and docs in this repo: for educational / personal use on your own device.
