<p align="center"><img src="ui/Assets/icon.png" width="128" alt="Screenlet icon"></p>

<h1 align="center">Screenlet for Windows</h1>

<p align="center">Secondary display solution for Windows using an Android tablet,<br>
featuring multi-touch and stylus support over USB-C or Wi-Fi.</p>

---

*Screenlet for Windows* is the Windows host implementation of the Screenlet ecosystem. The client tablet runs [Screenlet Companion](https://github.com/DavideLoconte/Screenlet-companion). Alternative host implementations include [Screenlet for macOS](https://github.com/DavideLoconte/Screenlet-macos) and [Screenlet for GNOME](https://github.com/DavideLoconte/Screenlet-linux), all communicating via the [Screenlet protocol](PROTOCOL.md).

> [!NOTE]
> The current version is in development and prone to changes.

## Usage

1. Download the installer from the [Releases](../../releases) page and complete the setup wizard. Windows prompts once to approve the virtual display driver installation.
2. Connect the tablet via a USB cable or ensure both devices reside on the same Wi-Fi network, then launch Screenlet.
3. Select **Connect** next to the detected tablet. On initial connection, verify that the six-digit verification code matches on both displays. If multiple tablets are connected over USB, each appears as a separate entry, allowing one active display session at a time.

Selecting **Disconnect** cleanly terminates the session. When the tablet is detached, it may prompt for MTP file access permission as it normally does on connection. Screenlet functions regardless of how this prompt is answered.

The configuration window provides display settings consistent with the other desktop clients: Extend or Mirror (selecting a specific host monitor), Resolution selection, Optimization presets, and Connection preference. The Advanced section exposes fine-grained controls for refresh rate, video codec, bitrate, maximum frame size, packetization, keyframe intervals, and live latency diagnostics. An option is available to automatically establish a display session whenever a paired tablet is connected via USB.

## Architecture

| Component | Implementation Details |
|---|---|
| Virtual monitor | [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) (MIT-licensed, signed), embedded directly within `screenlet.exe` |
| Capture and encoding | Desktop Duplication API and Media Foundation: GPU-accelerated H.264 or HEVC, falling back to software H.264 |
| Touch and stylus | Synthetic pointer injection using Windows Pointer APIs, supporting pressure, tilt, and hover |
| USB transport | Android Open Accessory protocol implemented over WinUSB |
| Application core | `screenlet.exe` (Rust): Background system tray service and streaming engine; `ScreenletWindow.exe` (C#, WinUI 3): Standalone UI process active only while open |

Because virtual display creation and USB driver reconfiguration require administrative privileges, a lightweight Windows background service (`ScreenletDisplay`) performs these privileged operations on behalf of the unprivileged application. The virtual monitor lifecycle is tied to a named pipe held open by the main application, ensuring the display is removed automatically when the session terminates.

### USB Transport Architecture

Windows restricts user-mode USB communication to WinUSB. Because an Android device operating in accessory mode lacks a default Windows driver, the installer provisions a WinUSB configuration signed by a machine-local certificate. The installed driver utilizes standard Microsoft WinUSB binaries.

When USB debugging is enabled on the tablet, accessory handshake requests are routed through its debugging interface; consequently, conflicting `adb` server processes must be stopped (`adb kill-server`). When USB debugging is disabled, the service temporarily claims the device via WinUSB during connection setup. Upon session termination, the service cycles the USB port state, prompting the device to return to standard MTP file-transfer mode in Windows Explorer.

## Latency Optimization

Measured on an Intel UHD Graphics 620 system running Windows 11 with a Samsung Galaxy Tab S6 Lite connected over USB at 2000×1200 @ 60 Hz: 24 ms total latency from screen capture to decoded display. Host-side pipeline duration alone at 1920×1200:

| Encoder Configuration | Pre-Processing Delay | Encode Duration | Host Pipeline Latency |
|---|---|---|---|
| Intel Quick Sync H.264 | 1.8 ms | 11 ms | 13 ms |
| Intel Quick Sync HEVC | 1.3 ms | 12–17 ms | 14–18 ms |

The encoder defaults to its fastest low-latency profile, except under the Sharpest preset, where it adopts the highest quality profile that reliably sustains 60 Hz.

```bash
screenlet --bench 10 [hevc]           # Benchmark host capture and encode latency
screenlet --show-cable 20 [options]   # Stream to a USB-connected tablet with real-time latency logging
screenlet --show-wifi 20 [options]    # Stream over Wi-Fi (options: mirror, h264, hevc, latency, clarity, 60, 120, small, large, pattern)
screenlet --show-direct 20 [options]  # Stream over a tablet-hosted Wi-Fi Direct group
```

## Building from Source

### Requirements

- Rust with the `x86_64-pc-windows-gnu` target and MinGW.
- .NET 10 SDK.
- Inno Setup compiler.

### Compilation

```bash
cargo +stable-x86_64-pc-windows-gnu test --target x86_64-pc-windows-gnu
cargo +stable-x86_64-pc-windows-gnu build --release --target x86_64-pc-windows-gnu
dotnet publish ui/Screenlet.csproj -c Release -o dist/window
```

To assemble the installer, copy `screenlet.exe` into the `dist` directory and compile `installer/screenlet.iss` using `iscc`. The engine can also be cross-compiled from Linux using `tools/dev.sh cargo build --release`.

Continuous integration tests and builds on every commit. Tagging a release (`v*`) publishes the generated installer package.

## Validation Status

Tested and verified on a Samsung Galaxy Tab S6 Lite with an Intel UHD Graphics 620 host:
- Pairing verification and key exchange.
- Extend and Mirror desktop modes.
- Hardware-accelerated H.264 and HEVC encoding.
- Transport over Wi-Fi and USB (with USB debugging enabled and disabled).
- Multi-touch gestures and S Pen stylus input.

Additional hardware compatibility tests:
- Google Pixel 9a: Extend and Mirror over Wi-Fi and USB; touch input.
- Bigme HiBreak Pro: Extend over Wi-Fi; H.264, HEVC, and Mirror over USB; touch input. On the HiBreak Pro, decoder buffer queuing increases to approximately 100 ms during full-screen motion, prompting adaptive bitrate throttling; stationary screen content settles at approximately 40 ms.

## Roadmap

- Installer testing across fresh Windows installations (validating driver installation, service registration, and WinUSB INF catalog association).
- Complete high-refresh-rate USB streaming benchmarks (e.g., evaluating 100 Hz H.264 profiles).
- Validation of Wi-Fi Direct reconnection flows when switching network interfaces (`--show-direct`).
- Dedicated GPU validation: NVENC and AMD AMF hardware encoding paths, including hardware pointer blending.
- High-DPI display scaling for tablets with resolutions of 2560 pixels or wider.
- Stream fidelity analysis (PSNR measurement) matching the macOS client implementation.

## License

Distributed under the [MIT License](LICENSE). Screenlet originated as a fork of [Plus One](https://github.com/GabrieleSantangelo/PlusOne) by Gabriele Santangelo.

## AI Disclosure

Much of this codebase was generated with the assistance of Anthropic's Claude model through Claude Code, under direct human architectural guidance, specification, and hardware verification.
