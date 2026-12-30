# OmniBCI GUI 使用指南

[English](README.md) · [最新版](https://github.com/Omni-Intel/omnibci-gui-public/releases/latest) · [历史版本](https://github.com/Omni-Intel/omnibci-gui-public/releases)

## 下载与启动

v0.8.2 的三个版本均支持八导和 32 导设备，界面为简体中文。只需采集和录制时，选标准版即可。

| 版本 | 用途 | Windows x86_64 | Linux x86_64 |
| --- | --- | --- | --- |
| **标准版** | 采集、显示和录制 EEG | [EXE](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_x86_64-pc-windows-msvc.exe) | [AppImage](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_x86_64-unknown-linux-gnu.AppImage) |
| **API Control** | 通过 HTTP API 控制设备和采集 | [EXE](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_api-control_x86_64-pc-windows-msvc.exe) | [AppImage](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_api-control_x86_64-unknown-linux-gnu.AppImage) |
| **Forwarding** | 通过 LSL 或 WebSocket 转发实时数据 | [EXE](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_forwarding_x86_64-pc-windows-msvc.exe) | [AppImage](https://github.com/Omni-Intel/omnibci-gui-public/releases/download/v0.8.2/omnibci-gui_v0.8.2_unified_forwarding_x86_64-unknown-linux-gnu.AppImage) |

- **API Control** 默认启动本机 HTTP 服务。打开 `http://127.0.0.1:8766/v1/status` 可查看状态，访问 `/v1/info/capabilities` 可查看支持的功能。
- **Forwarding** 打开“工具 → Trigger / 转发”。使用 LSL 时勾选“LSL 实时输出”。使用 WebSocket 时先勾选“启用 Web API / Trigger”，再打开“WebSocket 实时转发”。WebSocket 客户端默认连接 `ws://127.0.0.1:8766/v1/stream`。如果需要通过 HTTP 控制设备，请选 API Control。

可按 [校验方法](README.md#verify-the-download) 计算下载文件的 SHA-256，并与[校验清单](SHA256SUMS)中对应文件的值比对。GitHub 自动生成的 Source code 压缩包仅包含本仓库的文档和许可材料。

Windows 下双击 EXE 即可启动。Linux 下在下载目录执行以下命令。示例使用标准版，其他版本请替换为实际下载的文件名。

```sh
chmod +x omnibci-gui_v0.8.2_unified_x86_64-unknown-linux-gnu.AppImage
./omnibci-gui_v0.8.2_unified_x86_64-unknown-linux-gnu.AppImage
```

## 连接与录制

> [!WARNING]
> 人体 EEG 采集必须使用电池供电和符合要求的电气隔离。不得让未隔离的 USB 或市电设备形成到人体的导电通路。

1. 打开“设备 → 连接设备…”，选择连接方式。确保其他软件没有占用同一设备。
2. 点击“刷新”，选择目标设备并连接。使用 ESB 接收器时，先连接接收器，再选择下游采集板。
3. 核对设备型号、通道和采样率后，选择“录制目录”，点击“开始采集”。
4. 点击“停止采集”，等录制收尾完成再断开。保留 BDF+ 文件及同名 JSON，以便核对录制配置。

| 设备 | 连接方式 | 采样率 |
| --- | --- | --- |
| EEG-8 V0、V1，固件 3.x | USB 数据口或 BLE | 250、500、1000 Hz |
| EEG-8 V2，固件 3.x | USB 数据口或 BLE | 250、500、1000 Hz，USB 另支持 2000 Hz |
| EEG-32 | USB 数据口或 ESB 接收器 | 按设备报告的能力选择，支持的配置可达 1000 Hz |

### EEG-8 使用提示

- EEG-8 固件 3.1.0 起使用 BLE V6。V1、V2 通过 USB 或 BLE 采集时自动记录硬件触发。V0 没有外部触发输入。旧固件由软件自动选择兼容格式。
- 3.x 固件支持选择已启用的通道进行单次或连续测量。先停止采集和录制，使用 SRB1 参考，确认设备处于正常 EEG 输入模式并关闭在线脱落检测。
- 从 USB 切换到 BLE 前，先停止采集并断开串口，让设备恢复广播，再刷新 BLE 列表。

## 无法连接时

确认选中主板的数据口，检查其他采集程序是否占用了设备。若刚刚更换连接方式，请重新扫描并核对设备身份。若身份校验失败，请核对设备与固件版本后重新连接。

[版本说明](https://github.com/Omni-Intel/omnibci-gui-public/releases/tag/v0.8.2) · [软件许可](LICENSE) · [第三方声明](notices/README.md)
