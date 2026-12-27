# Arcyn Monitor

A small, fast hardware monitor that sits in a corner of your screen. Written in Rust.

<p>
  <img src="docs/dashboard.png" alt="Dashboard" width="272">
  &nbsp;&nbsp;
  <img src="docs/osd.png" alt="OSD overlay" width="250">
</p>

## Features

- **Live temperatures**: CPU, GPU (edge and hotspot), RAM (DDR5) and every disk, in a compact widget that takes little screen space
- **Usage**: CPU total and each core, GPU load, power, clock and fan, RAM
- **Internet speed in real MB/s**, updated twice a second, with Mbps next to it. Only the adapter that actually carries your internet is measured (it follows Wi-Fi, Ethernet or phone tethering), so LAN file copies and VPN tunnels don't inflate it.
- **Speed bar**: a small always-visible download/upload bar you can drag anywhere
- **RAM clean and Boost**: free memory that apps hold but don't use, or close chosen background apps and clean in one click. Optional auto clean when RAM stays above a limit. RAM clean works on Windows only; on macOS and Linux, Boost closes the apps you choose.
- **Storage**: used space, temperature and health (SMART) for every drive
- **History**: a point is saved every 5 s for 90 days (you can change this). View Live, 1 h, 6 h, 24 h, 7 d, 30 d or 90 d with min, avg and max. Click any moment to compare **then vs now**, including which app was the heaviest. The data is plain CSV, so it opens in Excel or Sheets.
- **Alerts and notifications**: high CPU, GPU or RAM temperature, RAM almost full ("apps may crash"), CPU busy for a long time, disk failing or full. Each alert names the app causing it.
- **Processes**: apps grouped by name, with suggestions for heavy or unneeded background apps. End any of them from inside the app (system processes are protected).
- **Stress test and benchmark**: puts 100% load on all CPU cores and the GPU (Vulkan, DirectX 12 or Metal). Shows a GFLOPS score, live temperatures and a throttling check. Stops by itself at 95 °C. Copy the result or save it as an image to share.
- **Two styles**: a compact dashboard, or a minimal OSD overlay for gaming. Double-click to switch. Per-core bars and a usage graph can be turned on in Settings.
- Starts with the computer, snaps to any corner or can be dragged anywhere. Other apps can cover it (or keep it on top in Settings). Tool windows open docked beside the widget.

## Download

Go to [**Releases**](https://github.com/arcyntech/arcyn-monitor-releases/releases/latest):

| OS | File | Notes |
|---|---|---|
| Windows 10/11 | `ArcynMonitor-Setup-x.y.z.msi` | Recommended. Also replaces version 1.2.7 and older; your settings and history stay. |
| Windows (portable) | `...-windows-x64-portable.zip` | No install needed. Run `arcyn-monitor.exe`. |
| macOS 11+ (Apple Silicon and Intel) | `...-macos-universal.dmg` | Drag to Applications. The first time, right-click the app and choose **Open**. |
| Linux x64 | `...-linux-x64.tar.gz` | Extract it and run `./install.sh` |

> **Windows SmartScreen** may say "Windows protected your PC" because the app is not code-signed yet. Click **More info**, then **Run anyway**.

## Sensors per OS

| | Windows | Linux | macOS |
|---|---|---|---|
| CPU temp | CPU die sensor (AMD CCD / Intel package), average of the last second. Needs PawnIO and admin rights | `k10temp` (Tccd, else Tctl) / `coretemp` | Apple SMC/HID sensors |
| GPU | AMD (ADL), NVIDIA (NVML) | AMD (amdgpu), NVIDIA (NVML) | Apple GPU usage and temperature |
| RAM temp | DDR5 SPD hub (PawnIO) | `spd5118` / `jc42` | - |
| Disk temp and health | Built in | NVMe temp, `smartctl` for health | `diskutil` SMART status |

Notes for Windows:
- Real CPU core and RAM temperatures need the free [**PawnIO**](https://pawnio.eu) driver and administrator rights. To get the driver, open **Settings** and choose **Get PawnIO**. The installer sets up a logon task, so the app starts as admin **without a UAC prompt** each time.
- If you used the portable zip, open **Settings**, then **Restart as administrator**.

## Using it

- **Drag** the widget to move it. Use **Settings > Position** to snap it back to a corner.
- **Double-click** to switch between Dashboard and OSD.
- **Right-click**, or use the gear icon, to open Settings.
- The top icons open **History**, **Processes**, **Stress test** and **Settings**. **CLEAN RAM** (Windows) and **BOOST** sit under the readouts.
- Hover the speed bar or the DOWN/UP tiles to see which adapter is measured, the peak and how much was used this session.

Command line:

```
arcyn-monitor --selftest                 # print all sensor readings as JSON
arcyn-monitor --clean-ram [--deep]       # free unused RAM and print how much (Windows only)
arcyn-monitor --stress 60 [--cpu-only|--gpu-only]
arcyn-monitor --open history             # open a window at start (settings, procs, stress, history)
```

## Where your data is stored

- Windows: `%APPDATA%\ArcynMonitor\`
- macOS: `~/Library/Application Support/ArcynMonitor/`
- Linux: `~/.config/ArcynMonitor/`

It holds `config.json` and `history/YYYY-MM-DD.csv` files, plus `events.jsonl` (the alert and stress test log). Nothing is sent anywhere.

## License

Arcyn Monitor is free to use. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the open-source parts it includes.

## Issues and ideas

- Found a bug? [Report it here](https://github.com/arcyntech/arcyn-monitor-releases/issues/new?template=bug_report.yml). The form asks for your system and app version, so we can find the problem faster.
- Want a feature? [Suggest it here](https://github.com/arcyntech/arcyn-monitor-releases/issues/new?template=feature_request.yml).

If the app is useful to you, a star on this repo helps other people find it.
