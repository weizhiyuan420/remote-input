# RemoteD

局域网远程控制 —— 用一台电脑控制同一 Wi-Fi 下的另一台电脑，类似「Mac 控制 iPad」：鼠标推到屏幕边缘就滑进被控电脑，移回远端对侧边缘就回到本机。

- **控制端**：macOS / Windows / Linux / iOS / Android / HarmonyOS（鸿蒙）
- **被控端**：macOS / Windows / Linux
- **协议**：TCP 47820，二进制帧，密码握手（HMAC-SHA256），支持剪贴板同步、文件传输
- **发现**：mDNS `_remoted._tcp`，同一局域网自动发现设备，也可手动填写 IP

![RemoteD macOS 控制端](docs/images/remoted-macos.png)

## 下载（v1.0.2）

| 平台 | 文件 | 说明 |
|---|---|---|
| macOS | `ui-packages/RemoteD.app` | 图形界面（控制方 / 被控方），ad-hoc 签名（分发给他人建议用开发者证书重签） |
| macOS | `ui-packages/remoted-gui-macos-arm64` | 单文件 GUI |
| Windows | `ui-packages/remoted-gui-windows-x64.exe` | 图形界面 |
| Linux | `ui-packages/remoted-gui-linux-x86_64` | 图形界面 |
| iOS | `ui-packages/RemoteD-ios.app` | 控制端，需 Xcode 安装到设备 |
| Android | `ui-packages/remoted-android.apk` | 控制端，直接安装 |
| HarmonyOS | `ui-packages/remoted-harmony.hap` | 控制端（ArkTS），已签名 HAP（开发者 debug 签名，设备需在签名 profile 的 UDID 列表内） |

## 快速开始

1. **被控电脑**：打开 RemoteD，选择「被控方」，点「开始被控」。被控端会自动在局域网广播。
2. **控制电脑 / 手机**：打开 RemoteD，选择「控制方」，在设备列表里点击发现的电脑，或输入被控端显示的 **6 位连接码**（同一 Wi-Fi 下自动解析 IP 与端口）；也可手动填写 IP、端口 47820、密码 `remoted`，点「开始控制」。
3. **开始操作**：
   - macOS 边缘切换：鼠标推到本机屏幕所选方向的边缘，进入被控电脑；推回远端对侧边缘，或按 `Ctrl+Option+Cmd+M` 返回本机。
   - 触摸板（Mac 可选 / 手机默认）：拖动 = 移动鼠标，单击 = 左键，双指轻点 = 右键，双指滑动 = 滚轮，长按 = 按住拖动。
4. 连接后可以：复制粘贴自动双向同步剪贴板、在底部文字栏输入文字发送、点击「发送文件」选择文件发送到对方下载目录。

## 首次运行权限

**macOS 控制端**：系统设置 → 隐私与安全性 → 辅助功能 / 输入监控，勾选 RemoteD，然后重启 App。

**Windows 被控端**：首次启动如弹出防火墙提示，请允许「专用网络」访问，否则控制端连不上 47820 端口。

**Android**：首次连接同一局域网时允许本地网络访问；无需其他权限。

**iOS**：首次使用局域网时允许「本地网络」访问。

**HarmonyOS**：首次启动会申请读取剪贴板权限（用于剪贴板同步）；拒绝后仍可手动把内容粘贴到文本框发送。

## 常见问题

**连不上 / 设备列表为空**
- 确认两台设备在同一 Wi-Fi / 局域网。
- 手动填写被控电脑的 IP 和端口 47820 再点「开始控制」。
- 被控电脑的防火墙放行 TCP 47820。

**鼠标不流畅**
- 确认两端都是 1.0.2 版本；被控端需为最新版（Windows 被控端已改为绝对定位，消除指针加速）。

**键盘输入没反应**
- 确认被控端已重启为 1.0.2 版本；文字输入走 Unicode 注入，不依赖剪贴板。

**文件发到了哪里**
- 被控端默认保存在「下载/remoted」，也可以在「被控方」设置里修改保存目录；接收完成后会提示保存路径。

## 已知限制

- iOS / Android / HarmonyOS 只能作为控制方，不能被控。
- 只支持局域网 TCP，不支持公网穿透；跨网络可用手机热点 / 蓝牙网络共享让两台设备处于同一局域网。
- 被控端需要已登录的桌面会话（Linux 需要 `/dev/uinput` 权限）。

## 开发文档

想参与开发或了解各平台构建流程，请看 [docs/开发指南.md](docs/开发指南.md)。

若你熟悉 Linux C/C++、但不熟 iOS / Windows，请看 [docs/iOS与Windows开发入门.md](docs/iOS与Windows开发入门.md)：用本工程的真实代码对照这两个平台的工具链、权限、输入注入和 FFI。

鸿蒙控制端（ArkTS）的说明、权限与构建步骤见 [rust/mobile/harmony/README.md](rust/mobile/harmony/README.md)。
