# motexa-releases

## Current stable pilot: v0.12 (build 18)

Open **Settings → Motexa Update Center → Check for updates** on Stable, then download and approve installation while parked.

- [Download v0.12 APK](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.12.apk)
- Motexa Diagnostics Engine: parked, explicit read-only scan, MIL, stored/pending/permanent DTCs, conditional frame 0 and VIN. Offline English/Arabic code definitions and VIN-redacted text reports.
- Simulator 2.0: 13 total scenarios; five added fault/reply scenarios. Vehicle → Simulator 2.0 → Fault · misfire → Open Diagnostics → Scan vehicle.
- JVM diagnostics and regression tests passed. Physical adapter/ECU and Android head-unit validation remain pending. Existing layouts and features retained.

## Archived pilot: v0.11 (build 17)

Open **Settings → Motexa Update Center → Check for updates** on Stable, then download and approve installation while parked.

- [Download v0.11 APK](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.11.apk)
- Advanced Vehicle Data Engine: 15 supported standard Mode 01 PIDs, priority polling, source-aware fresh values and calculated fuel economy only from valid ECU fuel rate and speed.
- Simulator 2.0: open Vehicle → Simulator 2.0 → Start parked demo. Eight local synthetic scenarios use the shared ELM framing/engine; real OBD disconnects and GPS trip pauses. Demo stops on leaving Motexa.
- JVM simulator and regression tests passed. Physical Android/head-unit/Vgate/ECU validation remains pending. Existing themes, launcher and access features retained.

## Archived pilot: v0.10 (build 16)

On an existing Motexa install, open **Settings → Motexa Update Center → Check for updates** on Stable, then download and approve installation while parked.

- [Download v0.10 APK](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.10.apk)
- Hardware Engine: Vgate iCar2 Bluetooth 3.0 (Classic SPP) reference; standard read-only OBD-II telemetry, capability discovery, bounded foreground reconnect and GPS fallback.
- JVM ELM stream simulator and regression tests passed. Physical adapter, head-unit and vehicle compatibility have not yet been verified.
- Existing layouts retained, with hardware status and capability feedback.

## Archived pilot: v0.9.2 (build 15)

On an existing Motexa install, open **Settings → Motexa Update Center → Check for updates** on Stable, then download and approve installation while parked.

- [Download v0.9.2 APK](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.9.2.apk)
- [Update feed](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/motexa-updates.json)
- Head-unit signals: read-only discovery of lighting and speed setting candidates; park and run the OFF/ON/OFF lights calibration again. A verified binary lighting setting is preferred; if unavailable the existing calibrated Android/brightness or clock strategies remain available.
- Offline GPS speed diagnostics: local GPS permission/provider/visible and used satellites where available, speed quality independent of position/trip quality. Raw firmware speed candidates are diagnostic only and are not used as dashboard speed.
- Firmware-specific services are identified via package metadata only. No root, MCU writes, private vendor interface calls, or CAN control. Actual TS7 behavior requires the owner's parked diagnostics.
- APK and signature, feed metadata, and seven pure policy/regression suites passed.

## Archived pilot: v0.9.1 (build 14)

On an existing Motexa install, open **Settings → Motexa Update Center → Check for updates** on Stable, then download and approve installation while parked.

- [Download v0.9.1 APK](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.9.1.apk)
- [Update feed](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/motexa-updates.json)
- Audio Control: saved desired mic/call/media preferences, local audio device inventory, and optional parked speaker/microphone-level diagnostics. The preferences are **not applied to Think 5**; local tests do not establish remote phone routing.
- APK signature, package/version, metadata and regression tests passed. Actual TS7/Think 5 behavior still needs parked testing.
- Previous layouts, OBD pilot, Smart Auto, and the OTA update mechanism remain.

## Archived pilot: v0.9 (build 13)

If v0.8.2 is installed, use **Settings → Motexa Update Center → Check for updates** (Stable). Install while parked; Android installation approval is required.

- [Download v0.9 APK](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.9.apk)
- [Update feed](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/motexa-updates.json)
- Smart Auto: re-run lights calibration, then use adjustable clock fallback when the head unit does not publish a reliable lighting signal (06:00 / 18:00 default).
- Experimental read-only Bluetooth Classic OBD integration, pending hardware testing. Phone audio setup and test guidance; no forced microphone or audio routing. Existing preferences remain.
- APK build, signature, parser/policy and regression tests passed. Actual head-unit behavior of v0.9, OBD connection and microphone routing still require parked tests.

### Archived v0.8.x bootstrap / OTA test instructions (historical)

## Motexa OS Lite — OTA pilot

This public repository contains signed APK files and the update manifest only. No source code or private signing key is published here.

### Test in your parked vehicle

1. [Download and install the linked bootstrap: Motexa OS Lite v0.8.1](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.8.1.apk) (build 11).
2. Connect the head unit to Wi-Fi and open Motexa. The official pilot feed is preconfigured, and automatic checks are enabled by default when no explicit preference has been saved.
3. Open **Settings → Motexa Update Center**, select **Stable**, and check for updates if necessary.
4. Version **0.8.2** (build 12) should appear. Download it and confirm installation through Android's system installer. As usual, Android may require permission to install from Motexa.
5. Reopen Motexa and verify build 12 and your existing layout and app preferences.

If you already have v0.8, you can configure the full HTTPS feed directly instead of installing the bootstrap:

[Update manifest (raw JSON)](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/motexa-updates.json)

The update channel currently has a pilot build, not a production release. Existing layout and telemetry limitations remain; do not use the prototype as a safety-critical instrument. Test only while parked. Android installation approval is required.

### Artifact archive

- [v0.8.1 — initial linked installer](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.8.1.apk)
- [v0.8.2 — OTA test package](https://raw.githubusercontent.com/ahmadhozien/motexa-releases/master/apks/Motexa_OS_Lite_v0.8.2.apk)

Versioned APKs are retained as immutable release artifacts in this repository. The feed includes the exact size, SHA-256, package ID, version code and minimum Android version.
