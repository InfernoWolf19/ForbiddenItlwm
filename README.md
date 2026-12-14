<p align="center"><img src="docs/images/icon-512.png" alt="ForbiddenItlwm logo" width="180"></p>

<h1 align="center">ForbiddenItlwmEnhanced</h1>

<p align="center"><em>AirDrop, fast Instant Hotspot, Continuity Camera, and 24 kHz AAC-ELD AirPods Hands-Free for Intel Wi-Fi &amp; Bluetooth on macOS.</em></p>

**ForbiddenItlwmEnhanced** is a fork of [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) maintained by **mor3a**. Built directly on upstream `0.8.0-on-beta4`, it brings together Continuity Camera (`llw0`), a redesigned software-IRK Instant Hotspot path, and **the first working high-quality (`24 kHz AAC-ELD`) AirPods Hands-Free implementation on a Hackintosh with Intel Wi-Fi and Bluetooth**.

---

## ⚠️ Read Before Installing

- Kernel extensions run with full system privileges. Always test new kexts and `config.plist` changes on a **USB backup EFI** before touching your internal drive.
- Before installing major macOS updates, boot once without `-btleadv` and its companion flags.

---

## What's New in This Fork

### 1. High-Quality AirPods Hands-Free (`24 kHz AAC-ELD`) — First on Intel Bluetooth
On stock macOS with Intel Bluetooth cards, AirPods Hands-Free either drops out, crackles heavily, or falls back to low-bitrate 8 kHz CVSD. With `-btleadvhfpcodec`, **BTLEAdvFixup** unlocks clean wideband/ultra-wideband Hands-Free (`16 kHz mSBC` and `24 kHz AAC-ELD`) without touching your 48 kHz A2DP stereo playback:

- **Universal `bluetoothd` patching**: Page-independent pattern scanning enables `WBS` and `UWBS` codecs without hardcoded offsets.
- **Broadcom VSC handling**: Intercepts Broadcom-specific HFP vendor commands (`0xFC7E`, `0xFC1C`) so Intel controllers don't reject the stream setup.
- **USB Isochronous & SCO rate alignment**: Patches `bm3_usb` from `Alt 4` (`33 B/ms`) to `Alt 1` (`9 B/ms`, matching `2-EV3` 8 KB/s), enforces `2-EV3` with `Max_Latency <= 13`, and passes `firstFrameNumber = 0` directly on `IOUSBHostPipe::io` to eliminate `kIOReturnIsoTooOld` storms.
- **Kernel RX re-framing & BLE scan pause**: Re-frames Intel's 24/48/96-byte RX SCO packets into 60-byte AAC-ELD frames and pauses BLE scanning while SCO is active to prevent audio dropouts.

### 2. Fixed & Faster Instant Hotspot (`-btleadvswirk`)
Upstream's hardware IRK list path (`-btleadvirklist` alone) hits Intel controller resolving-list limits and can interfere with already paired Bluetooth audio devices. This fork adds **software IRK resolution** (`-btleadvswirk`) inside `BTLEAdvFixup`:

- Resolves private random addresses in kernel space without overloading the controller's hardware table.
- Connects to iPhone Instant Hotspot noticeably faster and more reliably.
- Leaves AirPods and other Bluetooth peripherals completely undisturbed.

### 3. Continuity Camera (`llw0`)
Built on upstream `0.8.0-on-beta4` (`llw0` low-latency interface) with AWDL BlockAck prioritization and real-time `llw0` scheduling flags (`-itlawdlrtgate`, `-itlawdlrtnoch6`) so wireless Continuity Camera works alongside normal Wi-Fi and AirDrop.

- Need to turn Continuity Camera off? Add `-itlawdlnollw` to `boot-args`.

### 4. AirPodsMode Menu Bar App + Kernel `Auto-HandsFree Lock`
Bundled in [`tools/AirPodsMode`](tools/AirPodsMode/README.md), **AirPodsMode.app** sits in your menu bar and shows:

- Live codec & sample rate (`🎧 A2DP 48k`, `🎧 24k AAC-ELD 🎤`, `🎧 16k mSBC 🎤`, `🎧 8k CVSD 🎤`).
- Live microphone activity indicator.
- **Auto-HandsFree Lock** (off by default):
  - When enabled while your Built-in Mic is selected, it sets `kern.btleadv_hfp_lock=1` in `BTLEAdvFixup.kext`, blocking apps (such as WhatsApp or browsers) from forcing your AirPods out of A2DP into Hands-Free mode.
  - Whenever you manually pick **AirPods Mic** in **macOS System Settings → Sound → Input**, the lock automatically pauses (`kern.btleadv_hfp_lock=0`) so `24 kHz AAC-ELD` Hands-Free works normally.

---

## Installation

### 1. Required Kexts (OpenCore `EFI/OC/Kexts`)
Make sure your `config.plist` loads these kexts in order (`Lilu` first):

1. `Lilu.kext`
2. `ForbiddenItlwm.kext` (built from this repo)
3. `BTLEAdvFixup.kext` (built from this repo)
4. `BlueToolFixup.kext`
5. `IntelBluetoothFirmware.kext`

> **Important:** Keep `IntelBTPatcher.kext` **disabled**. `BTLEAdvFixup.kext` handles the HCI and `bluetoothd` patches directly.

### 2. Recommended `boot-args`
Add the flags for the features you want under `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`:

| Flag | Purpose |
| --- | --- |
| `-btleadv` | Required base flag for `BTLEAdvFixup` (AirDrop / BLE advertising) |
| `-btleadvlocalkeys` | Reads paired LE keys from the local System keychain (Instant Hotspot) |
| `-btleadvirklist` | Enables IRK handling for paired devices |
| `-btleadvswirk` | Enables software IRK resolution for fast, non-disruptive Instant Hotspot |
| `-btleadvhfpcodec` | Enables `24 kHz AAC-ELD` / `16 kHz mSBC` AirPods Hands-Free & kernel `kern.btleadv_hfp_lock` |
| `-itlawdlrtgate` | Bypasses the `awdl0` doze send gate during active Continuity Camera (`llw0`) traffic |
| `-itlawdlrtnoch6` | Keeps the radio off 2.4 GHz channel 6 during active `llw0` streaming (also helps Bluetooth A2DP stability) |
| `-itlawdlnollw` | *(Optional)* Disables Continuity Camera (`llw0`) completely |

> **Tip:** Do **not** set `itlawdlbtcoex=2` in `boot-args`. Leaving `itlawdlbtcoex` unset keeps the default `NW` mode (`SYNC2SCO + HIGH_BAND_RET + MPLUT`), preventing 1–5 second Bluetooth A2DP audio dropouts on shared Intel 2.4 GHz antennas.

### 3. Build & Install `AirPodsMode.app` (Optional)
```bash
cd tools/AirPodsMode
chmod +x build.sh
./build.sh --install
open -a /Applications/AirPodsMode.app
```

---

## Tested Hardware

All features in this fork were developed and verified on the following single test machine:

| Component | Specification |
| --- | --- |
| Laptop | Lenovo IdeaPad 3 15ITL6 |
| CPU | Intel Core i3-1115G4 (Tiger Lake-U) |
| Wi-Fi | Intel Wi-Fi 6 AX201 (`8086:A0F0`) |
| Bluetooth | Intel Bluetooth (`8087:0AAA`, BT 5.1) |
| macOS / Bootloader | macOS Tahoe 26.7.1 / OpenCore 1.0.8 |
| Audio | AirPods Pro (48 kHz A2DP + 24 kHz AAC-ELD Hands-Free) |

Other Intel Wi-Fi/Bluetooth cards supported by `ForbiddenItlwm` (`AX200`, `AX210`, `AX211`, etc.) should benefit from the same patches, though they have not been tested directly on this fork.

---

## Credits

- Upstream AirDrop & AWDL implementation: [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm)
- Base Intel Wi-Fi & Bluetooth drivers: [OpenIntelWireless](https://github.com/OpenIntelWireless) (`itlwm`, `IntelBluetoothFirmware`)
- `BTLEAdvFixup` enhancements (`-btleadvswirk`, `-btleadvhfpcodec`, `kern.btleadv_hfp_lock`) & `AirPodsMode.app`: **mor3a**
