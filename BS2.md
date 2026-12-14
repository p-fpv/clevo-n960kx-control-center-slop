# Flydigi BS2 Cooling Pad — Reverse-Engineering Documentation

> Status: **fully reverse-engineered and live-verified on Linux** (2026-12-14).
> Gear-map corruption fixed via factory reset; physical button + indicator work correctly.
> Sources: decompiled `Flydigi.CoolerSdk.dll` / `SpaceStationService.dll` /
> `IntelligentCoolingService.dll` (inside the Windows app, see §8) + live hidraw tests.
>
> **This document is the ONE standalone reference for the device** — everything needed to
> understand and control the BS2 (protocol, commands, heartbeat, gear/power model, official-app
> control logic, gotchas, «build your own app» recipe §10) is inside this file; no other
> document or file is required reading.
>
> **Verification marks** used throughout:
> - ✅ — live-verified on real BS2 hardware (non-Pro, 3 gears) over Linux hidraw;
> - ⚠️ — **NOT verified on hardware**: derived only from decompiled official-app code /
>   renderer JS. May behave differently on the 3-gear BS2 (some look Pro-oriented — see §3.1).

## 1. Device identification

| Property | Value |
|---|---|
| Product | Flydigi BS2 laptop cooling pad (3 gears, non-Pro) |
| USB VID:PID | `37D7:1001` (BT Classic HID over uhid on Linux) |
| Linux node | `/dev/hidrawN` (N changes on every BT reconnect) |
| HID reports | in-report-id `0x01`, out-report-id `0x02`, 24 bytes per report |
| BT hosts | **one at a time** — phone app and laptop cannot control simultaneously |

Finding the device programmatically: resolve `readlink -f /sys/class/hidraw/hidraw*` and match
`37D7:1001` in the sysfs path (the `uevent` PRODUCT line may be empty).

### Permissions gotcha
Every BT reconnection recreates the hidraw node as `root:root 600`. Fix per reconnect:

```bash
sudo chgrp input /dev/hidrawN && sudo chmod 660 /dev/hidrawN
```

(A GUI running as root is not affected; a user-space daemon needs the chgrp/chmod or a udev rule.)

## 2. Transport & frame format

All device commands live **inside** the 5A A5 frame family (cooler sub-protocol):

```
out: [0x02 reportId][0x5A][0xA5][cmd][len][payload...][checksum]
                len = len(payload) + 2
                checksum = sum(frame[cmd .. last payload byte]) & 0xFF   (simple byte sum)
in:  [0x01 reportId][0x5A][0xA5][cmd][len][payload...]
```

- The C# SDK builds `array[0] = 1` ("endpoint") but `HidCommunicationProtocol.WriteDataImpl`
  overwrites byte 0 with the out report id `0x02` before the hidraw write.
- ACK: same cmd as request; success flag at `payload[0]` (frame byte `d[4]` after report-id strip):
  `1` = success.
- Frames are zero-padded to 24 bytes on the wire (write reportId + 24-byte frame = 25 bytes).
- Reference implementation in C#: `Flydigi.Common.data.command.AbstractCommand.CreateSimpleCommand`
  + `ByteExtension.Crc` (it is a plain sum, not CRC-8).

Worked examples (verified live):

| Action | Bytes written to hidraw |
|---|---|
| FactoryReset | `02 5A A5 06 02 08` |
| PowerOn | `02 5A A5 05 02 07` |
| Stop fan (gear-1 slot = 0) | `02 5A A5 26 05 00 00 00 2B` |
| GetGearSpeed (cmd 39) | `02 5A A5 27 02 2E` |

## 3. Command reference

### 3.1 Commands LIVE-VERIFIED on real BS2 hardware (non-Pro) ✅

| cmd | Name | Payload | Notes |
|---|---|---|---|
| 5 | **PowerOn** | – | Wakes device from `isShutdown` state. |
| 6 | **FactoryReset** | – | Restores factory gear map; device reboots into `isShutdown=True` afterwards. |
| 8 | SetDeviceGear | `[fanMode]` | **Raw** FanMode (1..3 = Gear1..3). Switches to the gear's stored slot speed. |
| 38 | SetFanMode / SetDeviceGearAndSpeed | `[fanMode-1, spL, spH]` | ⚠️ **wire gear byte = FanMode − 1**. Speed u16 LE. Writes the gear's stored slot speed **and** switches to it. Speed 0 accepted (fan stop). |
| 39 | GetGearSpeed | – | ACK `d[4..10]` = Gear1..Gear3 speeds, u16 LE. Read-only. |
| 34 | GetFanSpeed | – | ACK `d[4..8]` = current/target rpm, u16 LE. |
| 11 | getUID | – | resp bytes 4..17 = 13-byte UID hex (this unit: `1931f0f1f2f3f42cbb56506c546b`). |
| 33 | SetFanSpeed (gear mode) | `[spL, spH]` | **Negative result, live-tested**: ACKed but **IGNORED in gear mode** (BS2 non-Pro firmware). See §3.2. |
| 0xEF | heartbeat | – | Device pushes ~1–2 Hz spontaneously; parse per §4. |

FanMode enum (Flydigi.CoolerSdk): `Smart=0, Gear1=1, Gear2=2, Gear3=3, Gear4=4`
(Gear4/Smart unused on the 3-gear BS2).

### 3.2 ⚠️ NOT verified on hardware — decompiled/JS-derived only

**These commands were never sent to real hardware in this project.** They are recovered from
the decompiled official app (`Flydigi.CoolerSdk.dll`, `SpaceStationService.dll`,
`IntelligentCoolingService.dll`) and the Electron renderer JS. Treat the semantics as
*likely but unconfirmed*; behavior on the 3-gear BS2 (non-Pro) may differ — several look
**Pro-oriented** (BS2 Pro: 4 gears, up to 3300–4000 rpm; the official Performance curve
reaches 4000 rpm which exceeds the BS2's ~3000 physical ceiling).

| cmd | Name | Payload | Source | Why unverified / caveat |
|---|---|---|---|---|
| 35 | EnterSmartMode | – | C# SDK + service | Official app's continuous-speed control enters smart mode first (§7). Never sent by us; unknown if the non-Pro BS2 honors it. |
| 36 | ExitSmartMode | – | C# SDK | Pair of 35. Never sent by us. |
| 33 | SetFanSpeed (**smart mode**) | `[spL, spH]` | C# SDK | In gear mode it is IGNORED (verified); the official app uses it in smart mode — that combination is unverified on our unit. |
| 13 | SetIntelligentStartStop | `[mode]` 0=off, 1=immediate, 2=delayed | renderer JS + IPC enum | Possible *cleaner* device-side stop (no slot write). Never tested — could replace the off-slot trick if it works. |
| 12 | AutoStartOnPower | `[1\|2]` 1=on, 2=off | renderer JS | Auto-start on power-on. Never tested. |
| 42 | SetFanAccLevel | `[level]` | C# SDK | Fan acceleration level. Never tested. |
| 65 / 67 / 71 | RGB prepare / finalize / chunk | – / `[seq,…10B]` / – | renderer JS | RGB config sequence (buffer 24 bytes). Never tested. |
| 69 / 70 | RGB light get / set | – / `[0\|1]` | renderer JS | RGB switch. Never tested. |
| 72 | Gear light display | `[0\|1]` | renderer JS | Indicator on/off. Never tested. |

If you verify any of these on real hardware, move it to §3.1 with the observed behavior.

### The off-by-one trap
cmd 8 sends the **raw** FanMode; cmd 38 sends **FanMode−1**. Early experiments sent raw
1/2/3 through cmd 38 → device read gears 2/3/4 and cmd 38 also *writes the gear's stored
speed*, so the gear map got scrambled (observed: 1700/1900/1900 instead of factory values).
**Always follow the §3 semantics: raw FanMode for cmd 8, FanMode−1 for cmd 38.**

## 4. Heartbeat (cmd 0xEF, in-report)

After stripping the report id (`d = data[1:]`), `d[2] == 0xEF`, ≥13 bytes:

| Byte | Field |
|---|---|
| `d[4]` bit0 | `isShutdown` (1 = dock off / reset state, LED off) |
| `d[4]` bits1-2 | `runMode` |
| `d[4]` bit3 | `bleConnected` |
| `d[4]` bit4 | `usbConnected` |
| `d[4]` bits5-6 | `vbusStatus` |
| `d[5]` bit0 | `fanSmartMode` |
| `d[5]` bits2-3 | `intelligentStartMode` |
| `d[6]` bit0/1/2 | `ledOn` / `ledSmart` / `rgbOn` |
| `d[7..9]` | real fan speed, u16 LE |
| `d[9..11]` | aim (target) speed, u16 LE |
| `d[11..13]` | pack index, u16 LE |

Heartbeats are **spontaneous** (~2 Hz) — no request needed. They also arrive right after the
power button is pressed (`isShutdown=1` announcements) and BT stays connected throughout.

## 5. Gear model & factory reset

- Factory gear map of this unit (read via cmd 39): **Gear1=1700, Gear2=2400, Gear3=3000 rpm**.
  (Web numbers 1900/2700/3000 refer to another revision; there is **no SDK command to write
  gear speeds** — speeds are bound to gears through cmd 38 and the official app keeps its own
  config protobufs under `Configs/Cooler/<model>/...` next to the Windows app.)
- **Factory reset** = cmd 6. After ACK (`d[4]==1`) the device reboots into `isShutdown=True`
  (fan off, LEDs off). Wake with cmd 5 (PowerOn); if the state machine looks stale,
  power-cycle the pad (physical button / unplug).
- After the 2026-12-14 repair: physical gear button drives 1/2/3 correctly and the
  indicator follows (user-verified).

### Control model (live-verified 2026-12-14)
- Speeds are **bound to gears** on this firmware in gear mode:
  - **cmd 8** = switch to a gear (uses its stored slot speed; indicator follows);
  - **cmd 38** = **write** a speed into a gear's slot **and switch** to that gear.
- cmd 33 (SetFanSpeed) and cmd 38 with wire `0xFF` (Smart) are ACKed but **ignored** in gear
  mode → in gear mode there is **no non-destructive manual speed / stop**: “stop” = write 0
  into a gear slot (the official app behaves the same for gear-mode speed changes — its slider
  writes gear speeds via cmd 38). The official app's *automatic* control avoids this through
  smart mode (§7 — ⚠️ unverified on our hardware, decompiled-only).
- Speed 0 IS accepted at protocol level (fan stops, device stays powered; physical ceiling
  ~3000 rpm on BS2 — higher values are acked as overdrive = 100% duty).
- Consequence: writing wrong gear/speed pairs is exactly how the gear map got corrupted in
  early experiments (see the off-by-one trap above).

## 6. Power model

- **Power ON (software)** = cmd 5 PowerOn flips `isShutdown`→False (LED/indicator come on),
  **but after a factory reset the fan does NOT resume** — only a physical power cycle does
  (user-verified 2026-12-14: indicator lit, cooler silent until the physical button was used).
  ⇒ Reset procedure: cmd 6 → wait → **physical power off/on**.
- **Power OFF**: there is **no soft-off device command**. In the official app the
  `PowerControl(28681, powerOn=false)` IPC maps to **FactoryReset** (decompiled
  `Flydigi.ControllerService.data.CoolerRepository.PowerControl`):
  `!powerOn ? CoolerSdk.FactoryReset(...) : CoolerSdk.PowerOn(...)`.
  So "turn off" in the Windows app = factory reset + shutdown state. Don't expect a clean off.

## 7. Smart mode & continuous speed control (official app logic)

> ⚠️ **This whole section describes UNVERIFIED-on-our-hardware behavior**: it is reconstructed
> from decompiled official-app code only. We never sent cmd 35/36 or cmd 33-in-smart-mode to a
> real BS2 (non-Pro). The continuous-rpm control may be Pro-oriented (Performance curve reaches
> 4000 rpm > BS2's ~3000 ceiling). Live-test before relying on it (§10 step 7).

Decompiled from `IntelligentCoolingService.dll` and
`Flydigi.ControllerService.data.CoolerRepository` (both inside `SpaceStationService.exe`) —
this is how the official Windows app does automatic cooling, and the blueprint if you want
smooth control in your own app:

- **Mode**: the app puts the device into **smart mode** (`EnterSmartMode`, cmd 35) and then
  sets **continuous rpm** via cmd 33 (`SetFanSpeedCommand`). In smart mode cmd 33 is honored
  (in gear mode it is ignored — §5). Heartbeat `d[5]` bit0 reports `fanSmartMode`.
- **Control loop** (`CoolerRepository.IntelligentCoolingTimer`): **every 1000 ms** —
  compute `RecommendedSpeed` from host CPU/GPU temperatures + the speed curve; if
  `FanCurrentSpeed != RecommendedSpeed` → send cmd 33. No dwell, no bands — plain
  "mismatch → send" at 1 Hz.
- **Curve** (`SpeedCurve`, step-wise, °C → rpm):
  - Default = Quiet: 30→1300, 40→1300, 50→1700, 60→2100, 70→2700, 80→3000, 90→3300;
  - Performance: 30→1700, 40→1700, 50→2100, 60→1700, 70→3300, 80→3500, 90→4000.
  - Lookup is a step function (take the last point ≤ temp). An older interpolated variant
    exists in the code (`CalculateRecommendedSpeedOld`).
- **Hysteresis**: `HysteresisDelta = 2°C`, **asymmetric** — applied only when temperature is
  *decreasing* (rising temp acts immediately; falling temp is evaluated at `temp − 2°C`).
- **Deadband**: the service's own monitor path (2000 ms timer) only fires a change when
  `|new − last| > 50 rpm`.
- **Invalid/missing temperature** → recommended speed 1500 rpm. The pad is never stopped by
  the official app (min curve speed 1300).
- **Temperature source**: their own `TemperatureMonitor` over **LibreHardwareMonitorLib**
  (host CPU/GPU), read on demand each evaluation.
- **Status report to UI**: separate **2000 ms** timer pushes device details (gear speeds,
  current/target rpm, temps, recommended speed) to the renderer.

### Sleep/resume in the official app
- **Before suspend** (`HandlePowerEvent` → Suspend → `SnapshotSmartModeBeforeSuspend`): per
  connected device it stores **one bool** — "was in smart mode?" (`device.FanMode==0` OR
  config `FanConfig.Mode==0`). **No command is sent to the device; the fan keeps running
  during sleep.**
- **On resume**: log only.
- **On (re)connect** (`HandleFirstConnectionConfigSync`): loads the local protobuf config; if
  the device is NOT in smart mode but the snapshot says it was → **`[ResumeFix]`**: force
  `FanConfig.Mode=0`, restore a missing config from memory/defaults, then
  `ApplyLocalIntelligentCoolingToDevice` → set curve → `EnterSmartMode` (cmd 35) → on success
  start the 1 s control timer. So speed is back to the curve within ~1 s of reconnection.
- Takeaway for your own app: the device itself keeps its gear/slot state across host sleep
  (BT drops, device persists); a resume fix is only needed if you rely on mode state that can
  desync (they re-push smart mode + config).

## 8. Official app architecture (inside the Windows app)

- `SpaceStationService.exe` — .NET 8 single-file bundle (apphost) embedding managed
  assemblies: **`Flydigi.CoolerSdk.dll`** (HID transport + command layer),
  **`SpaceStationService.dll`** (service logic: device repository, power control, config),
  **`IntelligentCoolingService.dll`** (temperature monitoring over LibreHardwareMonitorLib +
  speed curve — §7).
- Renderer (Electron) talks to the device via **WebHID** directly, or to the service over a
  **named pipe with protobuf params** (IPC fallback; command ids: SetRunMode=28679,
  SetAutoStart=28680, PowerControl=28681, SetIntelligentStartStop=28682,
  cooler status report=28692…).
- Config protobufs (fan curves, «默认配置» = default config) live next to the app under
  `Configs/Cooler/<model>/{cache,onboard}/<uid>.dat` (format reference only — per-device UID).

## 9. Known gotchas

1. hidraw node recreated root:600 on every BT reconnect → chgrp/chmod per reconnect (§1);
   a udev rule would make it permanent. Node number also changes (hidraw2 → hidraw3 →
   hidraw4 …) — **always re-scan by vid:pid, never cache the path**.
2. cmd 38 gear byte is FanMode−1 (see §3 trap).
3. One BT host at a time.
4. After cmd 6 the pad sits in `isShutdown` — this is normal, not a bricked state; use cmd 5
   (but after a *factory* reset only a physical power cycle revives the fan — §6).
5. Writes with in-report-id 0x01 are silently ignored — always out report id 0x02.
6. Gear-mode firmware quirks: cmd 33 ignored (§5); software gear=3 via raw cmd 38 was ignored
   in early (off-by-one-corrupted) experiments — after the factory reset the map is sane.
7. Host-side: right after host resume from sleep, EC temperature sensors can report
   stale/transient values for ~2–3 s (observed 58–64°C vs a real 48°C). If your app drives the
   pad from host temperatures, wait for stabilized readings after wake before acting.
8. If you want to stop the pad when the host shuts down/sleeps: subscribe to logind
   `PrepareForSleep` (system D-Bus) — `true` fires at the start of the suspend/hibernate
   prepare phase, before processes freeze; SIGTERM covers shutdown. There is no clean
   software power-off command, so "stop" = write 0 into a gear slot (persistent).

## 10. Recipe: building your own BS2 app

Minimal working flow (Python-ish):

1. **Find**: glob `/sys/class/hidraw/hidraw*`, `os.path.realpath`, match `37d7` + `1001`
   (case-insensitive). Permissions: node is root:600 after each BT reconnect.
2. **Open**: `os.open(path, os.O_RDWR | os.O_NONBLOCK)`.
3. **Speak**: build `5A A5 cmd (len(payload)+2) payload checksum` (sum of cmd..payload & 0xFF),
   zero-pad the frame to 24 bytes, prepend report id `0x02`, `os.write`.
4. **Listen**: same fd (non-blocking + reader thread or select). Input frames start with report
   id `0x01` then `5A A5`. Heartbeats (`0xEF`) arrive spontaneously ~2 Hz — parse §4 for
   isShutdown/realSpeed/aimSpeed/fanSmartMode.
5. **Read state**: cmd 39 → gear slot speeds (u16 LE ×3); cmd 34 → current/target rpm.
6. **Control**: cmd 8 to switch gears; cmd 38 `[gear−1, rpmLo, rpmHi]` to write a slot and
   switch; stop = cmd 38 `[0, 0, 0]` (gear-1 slot ← 0). ⚠️ gear byte = FanMode−1 for cmd 38,
   raw for cmd 8.
7. **Smooth control (optional, like the official app)** — ⚠️ **UNVERIFIED on hardware**: cmd 35
   EnterSmartMode, then cmd 33 rpm at ~1 Hz with a step curve + 2°C falling-edge hysteresis
   (§7). Live-test first — we have not sent cmd 35/36 or cmd 33-in-smart-mode to a real BS2;
   possibly Pro-oriented.
8. **Power**: cmd 5 wake from isShutdown; cmd 6 factory reset (then physical power cycle!).
9. **Host sleep/shutdown (optional)**: logind PrepareForSleep / SIGTERM → write the stop frame
   (§9.8). Remember the stop is a persistent slot write — restore afterwards.
10. **Reconnect**: after host sleep the hidraw node changes — rescan by vid:pid periodically
    (e.g. every 5 s while disconnected; rescan immediately on `PrepareForSleep(false)`).
