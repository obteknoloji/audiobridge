# AudioBridge

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D4?style=flat-square&logo=windows)](https://www.microsoft.com/windows)
[![Runtime](https://img.shields.io/badge/.NET%20Framework-4.x%20(Built--in)-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/)
[![Audio API](https://img.shields.io/badge/Audio-WASAPI%20Loopback-00b894?style=flat-square)](#how-it-works)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20External%20DLLs-success?style=flat-square)](#requirements)
[![Origin](https://img.shields.io/badge/Built%20for-%C3%9C%20Toolbox-00d2d3?style=flat-square)](https://github.com/obteknoloji/u-toolbox)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](https://www.gnu.org/licenses/gpl-3.0)
[![Türkçe](https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e%20Oku-e74c3c?style=flat-square)](README.md)

**AudioBridge** is a lightweight, single-file C# CLI utility that clones Windows system audio in real time from the default playback device to one or more secondary output devices simultaneously using native **WASAPI Loopback** and **COM Interop** — with **zero external dependencies** and no third-party audio libraries (such as NAudio or VB-Cable).

Originally built as the dual/multi-audio engine for [**Ü Toolbox**](https://github.com/obteknoloji/u-toolbox), AudioBridge compiles directly with the built-in Windows C# compiler (`csc.exe`) into a tiny (~18 KB) standalone executable.

---

## Key Features

- **Zero External Dependencies:** Pure C# using direct Windows Core Audio COM interfaces (`IMMDeviceEnumerator`, `IAudioClient`, `IAudioCaptureClient`, `IAudioRenderClient`, `IAudioEndpointVolume`).
- **Low-Latency Multi-Output Streaming:** Captures system output via `AUDCLNT_STREAMFLAGS_LOOPBACK` and streams it simultaneously to multiple headphones, speakers, HDMI/DisplayPort monitors, or USB audio interfaces.
- **Hardware-Native Device Metadata:** Queries `PKEY_AudioEndpoint_FormFactor` and `PKEY_DeviceInterface_FriendlyName` directly from Windows so clients can categorize devices accurately without fragile name guessing.
- **Independent Volume & Mute Control:** Adjusts hardware endpoint volume (`IAudioEndpointVolume`) or falls back to safe PCM gain scaling without quadratic double-attenuation.
- **Live Interactive Control (`stdin`):** Change volume, mute state, or stop streaming on the fly from any parent process (Electron, Node.js, Python, PowerShell, etc.).
- **Built-in Safety Guards:**
  - **Feedback-loop prevention:** Automatically skips the default capture device if passed as a target.
  - **Duplicate target filtering:** Uses a case-insensitive `HashSet` to prevent double streams to the same device.
  - **Orphan-process protection:** Stops cleanly when `stdin` closes (e.g., if the parent app crashes or exits unexpectedly).
  - **Format & buffer safety:** Handles both 32-bit float and 16-bit PCM audio formats with `GetBufferSize()` bounds checking and `volatile` thread-safe fields.
- **Built-in Test Chime:** Plays a short 700 ms harmonic tone directly on any output device to verify routing.

---

## Requirements

- **OS:** Windows 10 or Windows 11 (x64)
- **Runtime:** .NET Framework 4.x (pre-installed on Windows 10/11)
- **Compiler (to build from source):** Built-in `csc.exe` (no Visual Studio installation required)

---

## Build from Source

Run the following command in PowerShell from the directory containing `AudioBridge.cs`:

```powershell
& "C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe" `
  /nologo /platform:x64 /unsafe /optimize+ `
  /out:AudioBridge.exe AudioBridge.cs
```

### Compiler Flags Explained

| Flag | Purpose |
| :--- | :--- |
| `/platform:x64` | Targets 64-bit Windows |
| `/unsafe` | Enables fast pointer-based PCM sample scaling and test-tone synthesis |
| `/optimize+` | Enables compiler optimizations for lower CPU overhead in the audio loop |
| `/out:AudioBridge.exe` | Outputs the standalone executable |

---

## CLI Reference

```text
AudioBridge.exe --list
AudioBridge.exe --stream <target1> [target2 ...]
AudioBridge.exe --set-volume <target> <0-100>
AudioBridge.exe --set-mute <target> <0|1>
AudioBridge.exe --chime <target>
```

> `<target>` can be `"default"`, a Windows endpoint **Device ID** (recommended, e.g., `"{0.0.0.00000000}.{...}"`), or a case-insensitive device name/substring.

### 1. List Active Output Devices (`--list`)

Prints all active render endpoints as UTF-8 JSON:

```powershell
.\AudioBridge.exe --list
```

**Example Output:**

```json
[
  {
    "id": "{0.0.0.00000000}.{2c20fd65-f9a3-4e5d-a00b-ac92aec62e01}",
    "name": "LG ULTRAGEAR",
    "isDefault": false,
    "volume": 100,
    "isMuted": false,
    "formFactor": 9,
    "interfaceName": "NVIDIA High Definition Audio"
  },
  {
    "id": "{0.0.0.00000000}.{d8f46428-6b30-4a2a-b867-a75bf9fb1b81}",
    "name": "Studio USB Headset",
    "isDefault": true,
    "volume": 85,
    "isMuted": false,
    "formFactor": 5,
    "interfaceName": "USB Audio Device"
  }
]
```

#### Common `formFactor` Values (`EndpointFormFactor`)

| Value | Windows Type | Typical Device |
| :---: | :--- | :--- |
| `1` | `Speakers` | Desktop speakers |
| `2` | `LineLevel` | Line-out / AUX |
| `3` | `Headphones` | Wired / BT headphones |
| `4` | `Microphone` | Microphone monitoring / USB mic |
| `5` | `Headset` | Gaming / USB / BT headset |
| `6` | `Handset` | Handset / earbuds |
| `7` | `UnknownDigitalPassthrough` | Digital passthrough |
| `8` | `SPDIF` | Optical / digital output |
| `9` | `DigitalAudioDisplayDevice` | HDMI / DisplayPort monitor or TV |
| `10` | `UnknownFormFactor` | Unclassified / generic endpoint |

---

### 2. Multi-Output Live Streaming (`--stream`)

Captures the system's **default playback device** in loopback mode and forwards audio to all specified target devices. You can pass **device names** (wrap multi-word names in quotes), partial substrings, or **exact Device IDs** (recommended for scripts/apps):

```powershell
# By device name (quickest for manual use)
.\AudioBridge.exe --stream "LG ULTRAGEAR"
.\AudioBridge.exe --stream "LG ULTRAGEAR" "ASUS VG27A"

# By exact Device ID (recommended for automation)
.\AudioBridge.exe --stream "{0.0.0.00000000}.{device-id-1}" "{0.0.0.00000000}.{device-id-2}"
```

#### `stdout` Status Messages

| Message | Meaning |
| :--- | :--- |
| `STATUS: RUNNING` | Capture and target renderers initialized; live streaming started |
| `STATUS: STOPPED` | Streaming ended cleanly |
| `WARN_INIT_TARGET: ...` | A specific target device failed, was duplicated, or matched the default capture device |
| `FATAL_ERROR: ...` | Capture or all targets failed to initialize |

#### Live `stdin` Commands (while `--stream` is running)

Send newline-terminated commands to `stdin`:

| Command | Example | Description |
| :--- | :--- | :--- |
| `VOL <target> <0-100>` | `VOL default 75` or `VOL LG ULTRAGEAR 50` | Sets endpoint volume (0–100%) |
| `MUTE <target> <0\|1>` | `MUTE {0.0.0...} 1` or `MUTE LG ULTRAGEAR 1` | Mutes (`1`) or unmutes (`0`) the device |
| `STOP` / `QUIT` | `STOP` | Stops streaming and exits cleanly |

> **Note:** In live `stdin` commands, do **not** put quotes around multi-word device names (write `VOL LG ULTRAGEAR 50`, not `VOL "LG ULTRAGEAR" 50`), because AudioBridge splits each line by the first and last space.

---

### 3. Standalone Volume Control (`--set-volume`)

Works with `"default"`, a device name (quoted if it contains spaces), or a Device ID:

```powershell
.\AudioBridge.exe --set-volume default 60
.\AudioBridge.exe --set-volume "LG ULTRAGEAR" 40
.\AudioBridge.exe --set-volume "{0.0.0.00000000}.{device-id-1}" 75
```

Returns `OK_VOL` on success or `ERROR_VOL: <message>` on failure.

---

### 4. Standalone Mute Control (`--set-mute`)

Works with `"default"`, a device name (quoted if it contains spaces), or a Device ID:

```powershell
.\AudioBridge.exe --set-mute default 1             # Mute default
.\AudioBridge.exe --set-mute "LG ULTRAGEAR" 1      # Mute by name
.\AudioBridge.exe --set-mute "LG ULTRAGEAR" 0      # Unmute by name
```

Returns `OK_MUTE` on success or `ERROR_MUTE: <message>` on failure.

---

### 5. Play Test Tone (`--chime`)

Plays a 700 ms three-note chime directly on the target output device (accepts `"default"`, device name, or Device ID):

```powershell
.\AudioBridge.exe --chime "LG ULTRAGEAR"
.\AudioBridge.exe --chime "{0.0.0.00000000}.{device-id-1}"
```

Returns `CHIME_OK` on success or `ERROR: <message>` on failure.

---

## How It Works

1. **Device Enumeration:** Instantiates `MMDeviceEnumerator` (`BCDE0395-E52F-467C-8E3D-C4579291692E`) and reads active render endpoints (`eRender`, `DEVICE_STATE_ACTIVE`) along with their `IPropertyStore` metadata (`FriendlyName`, `FormFactor`, and `DeviceInterface_FriendlyName`).
2. **Loopback Capture:** Activates `IAudioClient` on the default output device with `AUDCLNT_STREAMFLAGS_LOOPBACK` and obtains `IAudioCaptureClient`.
3. **Shared-Mode Renderers:** Initializes each target output device using `AUDCLNT_STREAMFLAGS_AUTOCONVERTPCM | AUDCLNT_STREAMFLAGS_SRC_DEFAULT_QUALITY` (falling back to plain shared mode if needed) so Windows handles sample-rate/channel conversion automatically.
4. **Copy & Control Loop:** Reads captured packets every ~5 ms, skips silent buffers via `AUDCLNT_BUFFERFLAGS_SILENT`, copies audio directly with `RtlMoveMemory` (`CopyMemory`) when hardware volume is active, and applies PCM scaling only when endpoint volume control is unavailable.

---

## Node.js / Electron Integration Example

```javascript
const { spawn, execFile } = require('child_process');

// List devices
execFile('AudioBridge.exe', ['--list'], { windowsHide: true, encoding: 'utf8' }, (err, stdout) => {
  if (err) throw err;
  const devices = JSON.parse(stdout);
  console.log(devices);
});

// Start live dual-audio stream
const bridge = spawn('AudioBridge.exe', ['--stream', targetId1, targetId2], {
  windowsHide: true
});

bridge.stdout.on('data', (chunk) => {
  const line = chunk.toString().trim();
  if (line === 'STATUS: RUNNING') {
    console.log('Audio mirroring active!');
    // Adjust volume live
    bridge.stdin.write(`VOL ${targetId1} 80\n`);
  }
});

// Stop gracefully
// bridge.stdin.write('STOP\n');
```

---

## Known Limitations

- **Clock Drift (Long Sessions):** Different hardware clocks (e.g., USB headset + HDMI monitor) may gradually drift over many hours without a software resampler; Windows buffers recover automatically without crashing.
- **Hot-Unplugging:** If the default playback device is disconnected or switched while streaming, restart the stream to bind to the new default device.

---

## Origin & License

AudioBridge was originally created for [**Ü Toolbox**](https://github.com/obteknoloji/u-toolbox) — an open-source Windows 11 optimization & utility suite.

This project is licensed under the [**GNU General Public License v3.0 (GPLv3)**](LICENSE) ([full text](https://www.gnu.org/licenses/gpl-3.0)).

- You are free to **use, study, modify, and contribute** to AudioBridge via Pull Requests.
- Any derivative work or software incorporating any part of AudioBridge **must also be released as open source under GPLv3** (closed-source/proprietary redistribution is not permitted).
