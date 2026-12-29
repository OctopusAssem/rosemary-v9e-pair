# rosemary-v9e-pair

**Verified pair** for **Xiaomi Redmi Note 10S** (`rosemary` / `secret`) — MIUI 14 / Android 13.

This repository ships the matched kernel + **SystemUI** spoofed manager only.

## Current release: `v9e-bakasu-v1.0.0`

| File | Role |
|------|------|
| `rosemary-miui_a13-v9e-AnyKernel3.zip` | Non-GKI kernel — BakaSU driver **35262** (`7b65bde0`) + SUSFS + root-grant fix |
| `systemui-manager-bakasu-v1.0.0-spoofed-v2only.apk` | Spoofed **SystemUI** manager built from upstream **BakaSU v1.0.0** |

### Manager identity (unchanged spoof)

- Package: `com.miui.system.components`
- Label: **SystemUI**
- Launcher icon: same SystemUI logo as before
- Unofficial notice: **Do not show this again** checkbox kept
- Signing: APK Signature **v2-only**, cert `eac9123b…` (kernel-registered)
- **App Info version** matches upstream BakaSU: **v1.0.0** / versionCode **35341**

### What changed vs the previous pair manager (35262)

Upstream BakaSU update from driver-era `7b65bde0` → tagged **v1.0.0** (manager restructure mobile/common, UAPI **7**, translations, WebUI, ksud/boot fixes, etc.).  
Spoof instructions (package / logo / dismiss checkbox) were **not** changed — only the upstream manager code + displayed version.

### Compatibility note

- Kernel zip is still **driver 35262 / UAPI 6** (v9e).
- Manager is **v1.0.0 / UAPI 7** (same as official BakaSU_v1.0.0_35341).
- You may see a kernel/manager feature mismatch banner until a kernel rebuild matches UAPI 7. Root path depends on your device setup (su_compat / grant). Flash at your own risk.

## Install

1. Backup boot / data.
2. Flash `rosemary-miui_a13-v9e-AnyKernel3.zip` if not already on v9e → reboot.
3. Install manager (in-place upgrade if same package+cert):

```bash
adb install -r systemui-manager-bakasu-v1.0.0-spoofed-v2only.apk
```

4. Open **SystemUI** → grant root. Use **Do not show this again** on the unofficial notice if needed.

## Hashes

- Manager APK SHA-256: `b3b84edbfdc0e12208567ebc4c0f200c4969132fe03c7b5da64fd0841e9878d1`
- Kernel zip SHA-256: `a648ad5022e2d81112c93633487d2910d67574e3d2405006adc19131eb07a826`

## Older release

Tag `v9e` still holds the previous manager (versionCode 35262) for rollback.

## Disclaimer

Flash at your own risk. Unofficial root can void warranty and may trip integrity checks if misconfigured.
