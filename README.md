# Radtel Android Link

![GitHub release downloads](https://img.shields.io/github/downloads/fgel/radtel-950-pro/total)

Radtel Android Link is an independent Android companion app by FG Apps for radios running compatible Ferrite firmware. The app has keypad layouts for the Radtel RT-950 Pro, Bajeton BJ-9000 and Radioddity Trivox. Bluetooth controls were tested on the RT-950 Pro.

## Install

1. Download [Radtel Android Link v1.91.1](https://github.com/fgel/radtel-950-pro/releases/download/v1.91.1/Radtel-Android-Link-v1.91.1.apk) and open the APK on an ARM64 Android phone running Android 8 or later.
2. Enable Bluetooth on the radio, open the app and grant Nearby Devices access. If needed, choose the radio in Settings.
3. Under Settings → Radio → Keypad layout, select your radio and save. For controls and optional MQTT sharing, open the in-app guide under Settings.

Version v1.91.1 · Build 137

## Optional push-to-talk (PTT)

On-screen PTT is off by default. If you only listen or scan, leave it off. To add the button, open **Settings**, select **Enable on-screen PTT** and tap **Save**. Connect to your radio, then press and hold **PTT** to transmit and release it to stop. See the [v1.90 release notes](https://github.com/fgel/radtel-950-pro/releases/tag/v1.90) for details.

## Known limitation

Band Scope shows live signal bars over Bluetooth in Radtel Android Link. On the RT-950 Pro, we verified the display with 30 and 60 bars and a 10 ms dwell per bar. Bluetooth display updates may arrive more slowly than the scope sweeps, so the app may miss brief signals or show fewer updates than the radio display. The cause has not been confirmed.

## Video demo

[Download the video demo (MP4)](https://github.com/fgel/radtel-950-pro/raw/refs/heads/main/demo.mp4). See three live scan slots, quick actions, model-specific keypads, all six LCD colours, squelch, the three home layouts and satellite tracking. The satellite section shows the path already travelled, the predicted path and how to switch passes.

## Screenshots

- [Live radio display and keypad](live-display.png)
- [About the app](about-the-app.png)

## Credits

Thanks to Alex Harvey and the Ferrite contributors. The APK includes Ferrite code for satellite calculations under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/).

Required Notice: Copyright 2026 Alex Harvey (https://ferritefw.dev)
