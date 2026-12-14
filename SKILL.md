---
name: tcl-tv-remote-remap
description: Remap the dedicated brand keys (Bilibili / iQiyi / Shopping) on TCL or FFALCON (Thunderbird, sold as Lei Niao in China) Android TVs, redirect the Home experience to the All Apps page, or swap the launcher. Trigger when the user mentions "my TV", "FFALCON TV", "Thunderbird TV", "TV remote buttons", "make this key open app X", "change the TV desktop", or "Home button". Contains the full ADB workflow, the CustomKey configuration format, the mandatory HotKey disable step, verification commands, rollback, and a verified dead-end list.
---

# TCL / FFALCON (Thunderbird) TV Remote Key Remapping

## When to use

The user wants any of the following on a TCL-based Android TV:

1. Remap one of the dedicated brand keys to open an app or the All Apps page.
2. Stop the Home key or boot sequence from landing on the stock content wall.
3. Replace the stock launcher with a third-party one.
4. Remove a preinstalled app.

"my TV" refers to the unit listed below unless stated otherwise. For a new unit, run the same procedure and update the device table afterwards.

## Known device

| Item | Value |
|---|---|
| Brand | TCL · FFALCON (Thunderbird / Lei Niao) |
| Model | TCL / FFALCON Smart TV Pro (device `T966D5`) |
| OS | Android 14 / SDK 34, Amlogic `t6x` |
| Address | `192.168.1.100:5555` (example; read the real one from the TV network screen) |
| Stock launcher | `com.tcl.cyberui/.MainActivity` |
| Target page | `com.tcl.cyberui/.application.AllApplicationActivity` (runtime instance `AllApplicationActivityPlugin`) |
| Vendor hotkey app | `com.tcl.common.shortcutmenu` (`/product/app/HotKey/HotKey.apk`) |
| Root | none |

Do not commit real LAN addresses or device serials to any public repository. Use the example values above when publishing.

## Connect

```powershell
adb connect <TV_IP>:5555
adb devices
```

- On `unauthorized`, accept the "always allow" dialog on the TV, then `adb disconnect` and reconnect.
- An `emulator-5554` entry often coexists; always pass `-s <TV_IP>:5555`.
- `adb server version doesn't match this client` restarts the daemon automatically; reconnect afterwards.

## Keycodes

| Key | keycode |
|---|---|
| Bilibili (bottom row, left) | 4171 |
| iQiyi (bottom row, right) | 4176 |
| Shopping / app bag (bottom row, center) | 4179 |
| Mode switch | 4156 |
| Red / Green / Blue | 4149 / 4150 / 4151 |

Confirm on a new unit with `getevent -l`, or by watching `TCLHotKey-KeyDispatchService` in logcat while pressing the key.

## How it actually works

The key is consumed in `system_server` at `TclPhoneWindowManagerEx.handleKeyBeforeDispatching`. Nothing reaches the app layer, so any app-side listener or interception is impossible.

The only supported hook is two global settings:

- `CustomKeyList` — a JSON array of keycodes, e.g. `[4156,4171,4176,4179]`
- `CustomKey_<keycode>` — one entry per key, holding a TCL `#Intent;` URI

**Execution order matters.** `system_server` runs our intent first, then the vendor `HotKey` app runs its built-in action and takes the foreground back. Measured success with configuration only: 40-60%. Measured success after disabling `HotKey`: 9/9.

## Procedure

### 1. Record the factory state

```powershell
adb -s <TV_IP>:5555 shell "settings get global CustomKeyList"
adb -s <TV_IP>:5555 shell "settings get global CustomKey_4171"
adb -s <TV_IP>:5555 shell "pm list packages -d"
```

Factory baseline is `CustomKeyList=[4156]` plus a single `CustomKey_4156` entry.

### 2. Disable the vendor hotkey app

```powershell
adb -s <TV_IP>:5555 shell "pm disable-user --user 0 com.tcl.common.shortcutmenu"
```

Measured side effects: none. The color keys are handled by `com.tcl.walleve`, the mode switch key by `com.tcl.cyberui`. `HotKey` only owns the three bottom brand keys.

### 3. Write the mapping

```json
{"behavior":[{"appnotinstall":{"intent":"#Intent;action=android.intent.action.MAIN;package=TARGET_PKG;component=TARGET_PKG/TARGET_ACT;S.fromPackageName=remote_control;end","type":1},"intent":"#Intent;action=android.intent.action.MAIN;package=TARGET_PKG;component=TARGET_PKG/TARGET_ACT;S.fromPackageName=remote_control;end","isGoogle":false,"keyaction":1,"type":1,"windowmutex":"USERMODE"}],"keycode":KEYCODE}
```

```powershell
$j = '{"behavior":[...],"keycode":4171}'
adb -s <TV_IP>:5555 shell "settings put global CustomKey_4171 '$j'"
adb -s <TV_IP>:5555 shell "settings put global CustomKeyList '[4156,4171,4176,4179]'"
```

Outer double quotes in the shell wrapper, inner single quotes protect the JSON on the device side.

### 4. Verify, three times

```powershell
adb -s <TV_IP>:5555 shell "input keyevent 3"; Start-Sleep 2
adb -s <TV_IP>:5555 shell "input keyevent 4171"; Start-Sleep 3
adb -s <TV_IP>:5555 shell "dumpsys window | grep mCurrentFocus"
```

Pass criteria: `AllApplicationActivityPlugin` or the intended package. If `com.tcl.subject.CyberSubjectActivity` or a `shortcutmenu` guide page appears, the vendor app was not fully disabled.

### 5. Map a label to a package

```powershell
adb -s <TV_IP>:5555 shell "pm list packages -3"
adb -s <TV_IP>:5555 pull <apk_path> .
aapt2 dump badging app.apk | Select-String "application-label|launchable-activity"
```

## Rollback

```powershell
adb -s <TV_IP>:5555 shell "pm enable com.tcl.common.shortcutmenu"
adb -s <TV_IP>:5555 shell "settings put global CustomKeyList '[4156]'"
adb -s <TV_IP>:5555 shell "settings delete global CustomKey_4171"
adb -s <TV_IP>:5555 shell "settings delete global CustomKey_4176"
adb -s <TV_IP>:5555 shell "settings delete global CustomKey_4179"
```

## Dead ends (verified, do not retry)

1. **Home key remap** — hard-coded to `com.tcl.cyberui/.MainActivity`. `CustomKey_3` has no effect.
2. **`cyberui_tabMode`** — reset to `null` by the system.
3. **Third-party launchers** — rejected with `signature not match for tcl <pkg>`. HOME-declaring packages must carry the TCL signature.
4. **Any self-signed APK** — `Install not allowed`, enforced in the package manager. Tested: `--skip-verification`, installer spoofing via `-i`, disabling verifier settings, force-stopping the installer, interactive install via file manager, `pm install --staged`, `--no-streaming`.
5. **Hidden desktop switcher** — `DeskSwitchActivityAlias` and `MlChangeSysActivity` throw `SecurityException: Shell cannot change component state`.
6. **`input tap`** — throws `ClassCastException: MotionEvent cannot be cast to KeyEvent`; only KeyEvent injection works.
7. **App-level key listening** — the event never leaves `system_server`.
8. **Accessibility overlay fallback** — users generally reject this; do not propose it unprompted.

## Site status template

Track per-site state in this format:

| Key | Mapping | Vendor app | Note |
|---|---|---|---|
| 4171 | All Apps | disabled | stable |
| 4176 | HD TV (`com.jerry.livehd`) | disabled | stable |
| 4179 | All Apps | disabled | stable |

## New unit checklist

1. Join the same Wi-Fi, enable developer options and network debugging.
2. `adb connect <IP>:5555`, accept the permanent authorization dialog.
3. Record the factory settings.
4. Re-confirm the three keycodes on the new hardware.
5. Disable `HotKey`, write `CustomKey`, verify three times.
6. Append the new device to the table above.

## Build toolchain (reference)

- JDK 17
- Android build-tools 35.0.0 (`aapt2`, `d8`, `zipalign`, `apksigner`)
- `android.jar` from platform 35

A minimal hand-built APK pipeline works, but the resulting APK cannot be installed on these TVs; keep the pipeline only for inspection work.

## Reporting style

Lead with the conclusion, state what changed, give the one-line rollback. The user is highly sensitive to bricking the TV; every change must be reversible in a single command.
