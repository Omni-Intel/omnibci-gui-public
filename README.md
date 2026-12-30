# OmniBCI GUI

[中文使用指南](GUIDE.zh-CN.md) · [Latest release](https://github.com/Omni-Intel/omnibci-gui-public/releases/latest) · [All versions](https://github.com/Omni-Intel/omnibci-gui-public/releases)

OmniBCI GUI is a desktop application for acquiring, displaying and recording EEG signals. All three editions support EEG-8 and EEG-32 devices. The interface is in Simplified Chinese.

## Download v0.8.2

| Edition | Use case | Windows x86_64 | Linux x86_64 |
| --- | --- | --- | --- |
| **Standard** | View and record EEG | [EXE](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_x86_64-pc-windows-msvc.exe) | [AppImage](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_x86_64-unknown-linux-gnu.AppImage) |
| **API Control** | Control devices and acquisition over HTTP | [EXE](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_api-control_x86_64-pc-windows-msvc.exe) | [AppImage](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_api-control_x86_64-unknown-linux-gnu.AppImage) |
| **Forwarding** | Stream live data via LSL or WebSocket | [EXE](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_forwarding_x86_64-pc-windows-msvc.exe) | [AppImage](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_forwarding_x86_64-unknown-linux-gnu.AppImage) |

Open the EXE on Windows. On Linux, mark the AppImage executable before opening it.

- **API Control** starts a local HTTP service at `http://127.0.0.1:8766` by default. Open `http://127.0.0.1:8766/v1/status` to check that it is running.
- **Forwarding** provides LSL and WebSocket output. Open **工具 → Trigger / 转发**. For LSL, select **LSL 实时输出**. For WebSocket, select **启用 Web API / Trigger**, then **WebSocket 实时转发**. The default WebSocket address is `ws://127.0.0.1:8766/v1/stream`. HTTP device control is available only in API Control.

[Release notes](https://github.com/Omni-Intel/omnibci-gui-public/releases/tag/v0.8.2) · [SHA-256 checksums](SHA256SUMS)

GitHub's automatic source archives contain the download documentation and notices. Choose the EXE or AppImage above to run the application.

## Connect a device

> [!WARNING]
> Use battery power and appropriate electrical isolation for human EEG acquisition. Never connect a person to an unisolated USB or mains-powered circuit.

1. Open **设备 → 连接设备…** and select the correct connection type.
2. For EEG-8, choose the USB data port or BLE. For EEG-32, choose the USB data port or the ESB receiver. When using the receiver, select the target board after connecting to it.
3. Refresh the list, connect and verify the board identity and sample rate. Close any other application using the same device.
4. Choose a recording folder in **录制目录**. Click **开始采集** to start acquisition. Click **停止采集** and wait for the recording to finish before disconnecting.

EEG-8 firmware 3.1.0 and later uses BLE V6. The GUI automatically records hardware triggers over USB and BLE on V1 and V2. V0 has no external trigger input. The GUI selects a compatible format for older firmware.

## Verify the download

Run the command for your platform in the download folder. These examples use Standard. For other editions, substitute the downloaded filename. Compare the result with the matching filename in [SHA256SUMS](SHA256SUMS).

**Windows PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\omnibci-gui_v0.8.2_unified_x86_64-pc-windows-msvc.exe'
```

**Linux**

```sh
sha256sum omnibci-gui_v0.8.2_unified_x86_64-unknown-linux-gnu.AppImage
```

## Licenses

[OmniBCI license](LICENSE) · [Third-party notices](notices/README.md)
