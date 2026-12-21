# Radtel Android Link

![GitHub release downloads](https://img.shields.io/github/downloads/fgel/radtel-950-pro/total)

Radtel Android Link is an independent Android companion app by FG Apps for radios running compatible Ferrite firmware. The app has keypad layouts for the Radtel RT-950 Pro, Bajeton BJ-9000 and Radioddity Trivox. Bluetooth controls were tested on the RT-950 Pro.

## Install

1. Download [Radtel Android Link v1.91.6](https://github.com/fgel/radtel-950-pro/releases/download/v1.91.6/Radtel-Android-Link-v1.91.6.apk) and open the APK on an ARM64 Android phone running Android 8 or later.
2. Enable Bluetooth on the radio, open the app and grant Bluetooth access. Android 12 and later asks for Nearby Devices access. Android 8–11 asks for location permission to scan for Bluetooth devices. If needed, choose the radio under Settings → Connection.
3. Under Settings → Radio → Keypad layout, select your radio and save. For controls and optional MQTT sharing, open the in-app guide under Settings.

Version v1.91.6 · Build 155

The app checks GitHub when opened, at most once per day. In **Settings → Help and information → About the app**, turn off **Check for updates automatically** or select **Check for updates** at any time. You choose when to install an available update.

## Radtel Wi-Fi Bridge for Windows

The Wi-Fi bridge is optional. Radtel Android Link works directly over Bluetooth without installing the Windows program. Use the bridge only if you want to operate the radio from farther away over your home Wi-Fi.

Use Radtel Android Link from another room by leaving a Bluetooth-capable Windows PC near the radio. Your Android phone uses home Wi-Fi to reach the PC. The PC uses Bluetooth to reach the radio and can join the same router over Wi-Fi or Ethernet. **Ferrite Console is not required.**

**Using Ferrite Console with the bridge:** Ferrite Console can show **Connected** over Bluetooth while the bridge is active. In testing, connecting Console this way interrupted the bridge. To use both at the same time, connect Ferrite Console through the radio’s **USB programming cable** and leave Bluetooth to the Windows bridge.

Both downloads are under **Assets** in the [v1.91.6 release](https://github.com/fgel/radtel-950-pro/releases/tag/v1.91.6). If you want to use the bridge, download the optional [Windows Wi-Fi bridge](https://github.com/fgel/radtel-950-pro/releases/download/v1.91.6/Radtel-Wi-Fi-Bridge-Windows-x64.exe).

1. On Windows, select your radio and start the bridge. Select **Show pairing QR code**.
2. On Android, open **Settings → Connection → Wi-Fi bridge**, tap **Scan QR code** and point your camera at the Windows QR code. Check the filled-in values and tap **Connect**.
3. With automatic connection enabled, Android tries the last successfully paired bridge first. If the bridge is unavailable or drops, Android tries direct Bluetooth. Keep the phone within Bluetooth range of the radio for that connection. Select **Wi-Fi bridge** again to return to the bridge. If Windows generated a new code, scan the new QR code.

The active connection is shown next to the green dot and under the Ferrite firmware version when connecting.

The bridge carries the radio display and keypad controls over the home network. Radio audio is not streamed.

## Optional push-to-talk (PTT)

On-screen PTT is off by default. If you only listen or scan, leave it off. To add the button, open **Settings → Connection**, select **Enable on-screen PTT** and tap **Save**. Connect to your radio, then press and hold **PTT** to transmit and release it to stop. See the [v1.91.2 release notes](https://github.com/fgel/radtel-950-pro/releases/tag/v1.91.2) for details.

## Known limitation

Band Scope shows live signal bars over Bluetooth in Radtel Android Link. On the RT-950 Pro, we verified the display with 30 and 60 bars and a 10 ms dwell per bar. Bluetooth display updates may arrive more slowly than the scope sweeps, so the app may miss brief signals or show fewer updates than the radio display. The cause has not been confirmed.

## Video demo

[Download the full video demo (MP4)](https://github.com/fgel/radtel-950-pro/raw/refs/heads/main/demo.mp4). The full tour shows live scanning, quick actions, model-specific keypads, LCD colours and display options, satellite tracking and APRS Traffic. The v1.91.2 update, recorded on Ferrite 0.9.17, also shows VFO tuning at 1 kHz and 10 kHz, the step arrows, modulation, direct access to HF and optional PTT.

## Screenshots

- [Live radio display and keypad](live-display.png)
- [About the app](about-the-app.png)

## Credits

Thanks to Alex Harvey and the Ferrite contributors. The APK includes Ferrite code for satellite calculations under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/).

Required Notice: Copyright 2026 Alex Harvey (https://ferritefw.dev)

Optional MQTT sharing uses [Eclipse Paho MQTT Java 1.2.5](https://github.com/eclipse-paho/paho.mqtt.java/tree/v1.2.5). See the upstream [license](https://github.com/eclipse-paho/paho.mqtt.java/blob/v1.2.5/LICENSE) and [notices](https://github.com/eclipse-paho/paho.mqtt.java/blob/v1.2.5/NOTICE).
