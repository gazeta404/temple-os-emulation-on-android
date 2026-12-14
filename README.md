# TempleOS Emulator for Android

A self-contained Android app that runs **TempleOS 5.03** in QEMU, with no root, no Termux setup, and no external VNC client. QEMU, the TempleOS ISO, the BIOS files, and a small VNC client are bundled inside the APK.

[![Download APK](https://img.shields.io/badge/Download-TempleOSEmulator.apk-2ea44f?style=for-the-badge)](../../releases/latest/download/TempleOSEmulator.apk)
![Version](https://img.shields.io/badge/version-1.8-blue)
![Platform](https://img.shields.io/badge/platform-Android%207%2B%20arm64-green)
![Status](https://img.shields.io/badge/status-experimental-orange)

![TempleOS installer running in the Android app](docs/screenshot.jpg)

## What it is

This project packages a complete TempleOS virtual machine for Android:

- QEMU system emulation, running entirely on the phone.
- A persistent virtual hard disk for an installed TempleOS system.
- A lightweight launcher for booting the Live CD or the installed HDD.
- A built-in VNC client that renders the QEMU display inside a WebView.
- Local-only HTTP and WebSocket services, bound to `127.0.0.1`.
- No root access and no external runtime.

The app is intended for retrocomputing, preservation, and experimenting with TempleOS on Android devices.

## APK details

| Item | Value |
| --- | --- |
| App name | TempleOS |
| Package | `org.templeos.emu` |
| Version | 1.8 (versionCode 9) |
| APK file | `TempleOSEmulator.apk` |
| APK size | 39,292,540 bytes (~37.5 MiB) |
| SHA-256 | `c66ed7d990b2b064682e7db9184ab8dd68834e3cb84d97215151032d255b9cf4` |
| Android | 7.0+ (API 24+) |
| Architecture | `arm64-v8a` only |
| Guest system | TempleOS 5.03 (`TOS_Distro`) |
| Emulator | QEMU 11.1.4 |
| Display | Landscape, fullscreen |
| Root | Not required |

> The APK is split-independent and includes native arm64 QEMU binaries. It will not run on 32-bit or x86 Android devices.

## Features

- **Live CD boot** — start TempleOS directly from the bundled ISO.
- **Installed HDD boot** — install TempleOS to a persistent 512 MiB raw disk and boot it later.
- **Adjustable virtual hardware** — 256–2048 MiB RAM and 1–4 virtual CPUs.
- **Optional user-mode networking** — disabled by default; can be enabled in Settings.
- **Built-in display client** — no separate VNC app, browser, or X server.
- **Touch and keyboard input** — tap the screen to focus input and use the Android keyboard.
- **Ctrl+Alt+Del button** — available from the on-screen toolbar.
- **Persistent disk** — the installed system survives app restarts.
- **Disk reset** — erase the virtual disk and start over from the Live CD.
- **Logs** — view the QEMU log in the app and export it as a text file.
- **No telemetry** — no analytics, ads, or remote tracking.
- **Offline by default** — the app only needs local loopback networking.

## Requirements

- Android 7.0 or newer (API 24+).
- An `arm64-v8a` device.
- At least 1 GB of free storage is recommended. The app extracts QEMU, the ISO, and a 512 MiB virtual disk on first launch.
- 2 GB of RAM or more is recommended. Use 2048 MiB guest RAM and 2 virtual CPUs for the TempleOS installer.

Tested on Android 17 (arm64) on a CPH2747. Other devices and Android versions are not tested.

## Installation

1. Download `TempleOSEmulator.apk` from the [latest release](../../releases/latest).
2. Allow installation from unknown sources for your browser or file manager.
3. Open the APK and install it.
4. Launch **TempleOS**.
5. On first launch, wait while the app extracts QEMU, the ISO, and the BIOS files. This can take a minute on slower devices.
6. If Android asks for storage permission, grant it. The app uses it for exported logs; the emulator itself stores its files in app-private storage.

The APK is signed with the project development key. If you previously installed a build signed with a different key, uninstall it before installing this one.

## First TempleOS installation

The Live CD boots the TempleOS installer. The installed system is written to a virtual disk inside the app.

1. Open **Settings** and set:
   - **RAM:** 2048 MiB
   - **CPU cores:** 2
2. Return to the launcher and tap **TempleOS Live CD**.
3. Wait for TempleOS to boot and start the installer.
4. Follow the on-screen TempleOS installer prompts.
5. When the installer shows `Reboot Now (y or n)?`, type `y` and press Enter.
6. The Live CD boot order starts the CD again after a reboot. To boot the installed system:
   - Press **Back** to return to the launcher, or press **Stop** first.
   - Tap **TempleOS HDD**.
7. TempleOS should now boot from the virtual hard disk.

> If TempleOS drops into the debugger with `Fault:0x32` while loading, the guest does not have enough RAM or CPU cores. Stop the VM, set 2048 MiB RAM and 2 vCPUs, then start the Live CD again.

### Useful TempleOS commands

After the installed system boots, try:

```text
Help;
Dir;
Cd("::/Demo");
Dir;
```

## Using the app

### Launcher

- **TempleOS Live CD** — boot the installer or a live session from the ISO.
- **TempleOS HDD** — boot the installed system from the virtual disk.
- **Settings** — change RAM, CPU cores, networking, reset the disk, or export logs.
- **Stop** — terminate the running QEMU process.

### Display and input

- Tap the VNC canvas or the input field to focus the Android keyboard.
- The toolbar includes **Ctrl+Alt+Del**, **Back**, and **Log** actions.
- A hardware keyboard is strongly recommended for function keys and modifier combinations.

### Settings

| Setting | Default | Range |
| --- | --- | --- |
| RAM | 512 MiB | 256–2048 MiB |
| CPU cores | 1 | 1–4 |
| Networking | Off | On/Off |

Changing RAM or CPU cores requires stopping and restarting the VM.

### Resetting the disk

**Settings → Reset disk** deletes the virtual hard disk and creates a new empty one. This erases the installed TempleOS system. Back up anything important first.

## How it works

The app runs without root:

1. `MainActivity` starts a local HTTP server on `127.0.0.1`.
2. The WebView loads the launcher from that server.
3. On first launch, QEMU, its shared libraries, the BIOS files, and the ISO are copied from APK assets into app-private storage.
4. QEMU starts with `-display none` and exposes its VNC server over a local WebSocket.
5. The local HTTP server proxies the WebSocket connection to QEMU.
6. The built-in VNC client renders the framebuffer and sends keyboard and pointer events back to QEMU.

QEMU runs as the app user. There is no root helper, no system-wide service, and no externally reachable port.

## Building from source

The build is designed for Termux on Android. It produces a signed APK using the local Android build tools.

### Prerequisites

- JDK 17 or newer.
- Android SDK platform 34 `android.jar`.
- `aapt`, `d8`, `zipalign`, `apksigner`, and `keytool` in `PATH`.
- `python3`.
- `qemu-system-x86_64` and its shared libraries, normally from the Termux `qemu-system-x86-64-headless` package.
- The TempleOS ISO at `isos/TOS_Distro.ISO`.

Place the Android SDK jar at:

```text
apk/sdk/android.jar
```

### Build

From the repository root:

```bash
cd apk
bash build.sh
```

The output is written to the parent directory:

```text
../TempleOSEmulator.apk
```

The build script:

- Copies QEMU, its libraries, the ISO, and the web assets into the APK.
- Compiles the Java sources with `javac`.
- Converts the class files with `d8`.
- Packages resources with `aapt`.
- Aligns and signs the APK with `apksigner`.

If `apk/templeos.keystore` does not exist, the script creates a development keystore automatically. Do not publish a production signing key or its passwords in the repository.

### Verifying the APK

```bash
apksigner verify --print-certs TempleOSEmulator.apk
sha256sum TempleOSEmulator.apk
```

## Troubleshooting

| Problem | What to try |
| --- | --- |
| First launch stays on “preparing” | Free storage space and restart the app. Extraction can take a minute. |
| QEMU exits immediately | Open the in-app log or `qemu.log`. Confirm the device is `arm64-v8a` and Android 7.0+. |
| TempleOS debugger shows `Fault:0x32` | Set 2048 MiB RAM and 2 CPU cores, then restart the Live CD. |
| Black screen after starting | Wait 10–30 seconds, then check the log. Stop and start the VM if it remains black. |
| Keyboard input does not work | Tap the display/input field first. Use a hardware keyboard for F1 and Ctrl combinations. |
| Reboot returns to the installer | The Live CD boot order is active. Use **TempleOS HDD** to boot the installed system. |
| App is killed in the background | Keep the app in the foreground and disable battery optimization for TempleOS. |
| Disk is corrupted or full | Use **Settings → Reset disk**. This erases the installed system. |

Logs are available in the app and, when storage is writable, at:

```text
/storage/emulated/0/emulation/logs/qemu.log
```

## Known limitations

- **arm64 only.** The bundled QEMU is built for arm64 Android.
- **TCG only.** There is no KVM acceleration on Android; performance depends on the device.
- **No audio.** QEMU is started without an audio backend.
- **No clipboard integration or shared folders.**
- **No USB passthrough.**
- **Soft-keyboard limits.** Android soft keyboards do not expose every TempleOS key combination. A hardware keyboard is recommended.
- **Russian-only launcher.** The Android UI is currently in Russian; TempleOS itself is in English.
- **Background execution.** The app uses a wake lock, but Android may still kill it under memory pressure.
- **Experimental.** Test on your own device before relying on it for anything important.

## Privacy

- No analytics, telemetry, ads, or remote crash reporting.
- The local HTTP/WebSocket server binds only to `127.0.0.1`.
- Logs and virtual disks are stored locally.
- QEMU user-mode networking is off by default. When enabled, the guest can make outbound network connections through QEMU's user-mode network stack.
- The app requests storage permission only to export logs; the VM files live in app-private storage.

## Repository layout

```text
.
├── apk/                 Android wrapper and build tooling
│   ├── src/             Java sources
│   ├── res/             App resources and icon
│   ├── www/             Launcher UI
│   ├── sdk/             android.jar (not committed)
│   └── build.sh         Build and signing script
├── web/                 VNC/noVNC web assets
├── isos/                TempleOS ISO (TOS_Distro)
├── disks/               Generated virtual disks
├── logs/                Generated logs
├── docs/                Screenshots and documentation
└── tools/               Local helper tools
```

## Credits

- **TempleOS** by Terry A. Davis. TempleOS is public domain.
- **QEMU** by Fabrice Bellard and the QEMU Project contributors. QEMU is licensed under GPLv2.
- **noVNC** and its contributors. noVNC is licensed mainly under MPL-2.0; see `web/LICENSE.txt`.
- **Termux** and the Termux QEMU package for the arm64 QEMU build.
- **Android Open Source Project** for the platform and WebView APIs.

TempleOS Emulator for Android is an independent project. It is not affiliated with the TempleOS project, the estate of Terry A. Davis, the QEMU Project, or noVNC.

## Licensing

The wrapper code in this repository does not yet include a license file. Choose and add a `LICENSE` before publishing.

Bundled third-party components keep their own licenses:

- TempleOS: public domain.
- QEMU: GPLv2. If you redistribute the APK, comply with the GPL, including making the corresponding QEMU source available.
- noVNC: MPL-2.0. See `web/LICENSE.txt`.

## Release checklist

- [ ] Build and sign the APK with your release key.
- [ ] Verify the APK installs and boots on a clean device.
- [ ] Update the version, APK size, and SHA-256 in this README.
- [ ] Create a GitHub release tagged `v1.8`.
- [ ] Attach `TempleOSEmulator.apk` to the release.
- [ ] Do not commit the signing keystore, passwords, personal logs, or virtual disks.
