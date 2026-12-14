# TCL / FFALCON (Thunderbird) Android TV — Remote Key Remapping

A field-tested guide for remapping the dedicated brand keys on a TCL-based Android TV — including **FFALCON** (Thunderbird, the TCL sub-brand sold in China as Lei Niao) — covering the Bilibili / iQiyi / Shopping keys and the ffalcon stock launcher, and making them land reliably on the page you actually want.

Everything here was verified on a real **FFALCON / TCL** set over ADB. The dead ends are documented too, so you do not have to rediscover them.

## TL;DR

- Brand keys are consumed inside `system_server` (`TclPhoneWindowManagerEx.handleKeyBeforeDispatching`) **before any app sees them**. App-level key listeners and accessibility interception are impossible by design.
- The supported hook is `Settings.Global`: `CustomKeyList` plus one `CustomKey_<keycode>` entry per key.
- Writing those entries alone is **not** enough: the vendor `HotKey` app fires its own built-in action right afterwards and steals the foreground. Success rate was measured at 40-60%.
- Disabling the vendor `HotKey` package makes the configuration authoritative. Measured 9/9 stable afterwards.
- Third-party launchers and any self-signed APK **cannot** be installed. The installer gate rejects them at the package manager level.

## Also known as

FFALCON · Thunderbird · Lei Niao (the Chinese brand name, romanized) · TCL Smart TV · TCL Smart TV Pro · FFALCON TV · TCL Google TV · Android TV 14

If your set is sold under the FFALCON badge in China or the Thunderbird badge elsewhere, the firmware and the key handling are the same as the TCL units described here.

## Tested hardware

| Item | Value |
|---|---|
| Brand | TCL · FFALCON (Thunderbird / Lei Niao, China market) |
| Model | TCL / FFALCON Smart TV Pro (device `T966D5`) |
| OS | Android 14 / SDK 34 |
| SoC | Amlogic `t6x` |
| Root | none (`ro.secure=1`, no `su`) |
| Stock launcher | `com.tcl.cyberui/.MainActivity` |
| Target page | `com.tcl.cyberui/.application.AllApplicationActivity` (runtime instance `AllApplicationActivityPlugin`) |
| Vendor hotkey app | `com.tcl.common.shortcutmenu` (`/product/app/HotKey/HotKey.apk`) |

## Keycodes

| Key | keycode |
|---|---|
| Bilibili (bottom row, left) | 4171 |
| iQiyi (bottom row, right) | 4176 |
| Shopping / app bag (bottom row, center) | 4179 |
| Mode switch | 4156 |
| Red / Green / Blue | 4149 / 4150 / 4151 |

Keycodes can differ between batches. Re-confirm on a new unit with `getevent -l` or by watching `TCLHotKey-KeyDispatchService` in logcat while pressing the key.

## Quick start

```bash
# 1. connect
adb connect 192.168.1.100:5555
adb devices

# 2. record the factory state first
adb shell "settings get global CustomKeyList"
adb shell "settings get global CustomKey_4171"

# 3. stop the vendor hotkey app (the key step)
adb shell "pm disable-user --user 0 com.tcl.common.shortcutmenu"

# 4. write the mapping
adb shell "settings put global CustomKey_4171 '<JSON>'"
adb shell "settings put global CustomKeyList '[4156,4171,4176,4179]'"

# 5. verify three times in a row
adb shell "input keyevent 3"; sleep 2
adb shell "input keyevent 4171"; sleep 3
adb shell "dumpsys window | grep mCurrentFocus"
```

## The configuration format

`CustomKey_<keycode>` expects a TCL-flavored `#Intent;` URI wrapped in their JSON schema:

```json
{
  "behavior": [{
    "appnotinstall": {
      "intent": "#Intent;action=android.intent.action.MAIN;package=TARGET_PKG;component=TARGET_PKG/TARGET_ACT;S.fromPackageName=remote_control;end",
      "type": 1
    },
    "intent": "#Intent;action=android.intent.action.MAIN;package=TARGET_PKG;component=TARGET_PKG/TARGET_ACT;S.fromPackageName=remote_control;end",
    "isGoogle": false,
    "keyaction": 1,
    "type": 1,
    "windowmutex": "USERMODE"
  }],
  "keycode": 4171
}
```

Replace `TARGET_PKG`, `TARGET_ACT` and `keycode`. Both `intent` fields must match.

## Useful targets

| Target | package / component |
|---|---|
| All apps page | `com.tcl.cyberui` / `com.tcl.cyberui/.application.AllApplicationActivity` |
| HD TV / live channels | `com.jerry.livehd` / `com.jerry.livehd/com.jerry.live.tv.SplashActivity` |
| Anything else | `pm path <pkg>` then `aapt2 dump badging` to read `launchable-activity` |

To map a package name to its human-readable label, pull the APK and run:

```bash
aapt2 dump badging app.apk | grep -E "application-label|launchable-activity"
```

## Rollback

```bash
adb shell "pm enable com.tcl.common.shortcutmenu"
adb shell "settings put global CustomKeyList '[4156]'"
adb shell "settings delete global CustomKey_4171"
adb shell "settings delete global CustomKey_4176"
adb shell "settings delete global CustomKey_4179"
```

## Dead ends (verified, do not retry)

1. **Remapping the Home key.** Writing `CustomKey_3` or adding `3` to `CustomKeyList` changes nothing. Home is hard-coded to `com.tcl.cyberui/.MainActivity`.
2. **`cyberui_tabMode`.** Written value is reset to `null` by the system; the launcher still opens on the first tab.
3. **Installing a third-party launcher.** Dangbei, Projectivy and friends all fail with `signature not match for tcl <pkg>`. Any package declaring itself as HOME must carry the TCL platform signature.
4. **Installing any self-signed APK.** Even after renaming the package to a vendor package id, the installer returns `Install not allowed`. Tried and failed: `--skip-verification`, `-i com.tcl.appmarket2`, `-i com.dangbei.zhushou`, disabling the verifier settings, force-stopping the installer, interactive install through a file manager, `pm install --staged`, `--no-streaming`.
5. **Enabling the hidden desktop switcher.** `DeskSwitchActivityAlias` and `MlChangeSysActivity` both throw `SecurityException: Shell cannot change component state`.
6. **`input tap`.** This firmware throws `ClassCastException: MotionEvent cannot be cast to KeyEvent`. Only KeyEvent injection works.
7. **App-level key listening.** The key event never leaves `system_server`; nothing reaches the app process.

## How the vendor action gets in the way

`logcat` shows the sequence clearly:

```
START u0 {act=... cmp=com.tcl.cyberui/.application.AllApplicationActivity ...}   <- ours
START u0 {act=com.tcl.action.subject.grid cmp=com.tcl.cyberui/.subject.CyberSubjectActivity ...}  <- vendor
```

Our intent fires first, the vendor intent fires second, and the second one wins the foreground. Removing the vendor app from the loop is what makes the mapping deterministic.

## Legal

This is personal use on hardware you own. Nothing here bypasses DRM, unlocks paid content, or touches vehicle/system safety paths. Modifying system settings may void the manufacturer warranty; that is a contract matter, not a legal one.

## License

MIT
