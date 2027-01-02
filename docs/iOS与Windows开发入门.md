# 给 Linux C/C++ 开发者的 iOS / Windows 入门

这份文档用 RemoteD 当教材。你已经熟悉 Linux 上的进程、`libc`、系统调用、`/dev/uinput`、套接字和动态库；下面把 iOS、Windows 里对应的概念，全部落到本仓库的真实代码上。

读完你应该能：

- 看懂 Windows 被控端怎么注入鼠标键盘、怎么读写剪贴板
- 看懂 iOS 控制端怎么用 Swift 调 Rust 静态库
- 知道这两个平台各自卡在权限、沙盒、签名、防火墙上的地方
- 在本机按正确顺序构建、安装、排查

配套阅读：`docs/开发指南.md`（全工程流程）、`rust/README.md`（命令行与平台细节）。

---

## 0. 先把三套世界观对齐

Linux 桌面开发大致是：

```
你的进程
  → libc / 系统调用
  → 内核设备（/dev/uinput、套接字、文件）
  → 可选：X11 / Wayland 客户端库
```

Windows 和 iOS 换了入口，但分层还在：

| 你在 Linux 上熟悉的 | Windows 对应物 | iOS 对应物 |
|---|---|---|
| `gcc` / `clang` + Makefile | MSVC（`cl.exe`）或 MinGW；本工程用 Cargo | Xcode + `clang`；本工程 Rust 先编静态库，再交给 Xcode |
| ELF 可执行文件 / `.so` | PE：`.exe` / `.dll` | Mach-O：App 包里的可执行文件；库是 `.a` |
| `extern "C"` 调 `libc` | `extern "system"` 调 `user32.dll` / `kernel32.dll` | Swift 通过 C ABI 调 `libremoted_core.a` |
| `/dev/uinput` 注入输入 | `SendInput`（user32） | 不允许注入；App 只能当控制端发事件 |
| `xclip` / Wayland clipboard | `OpenClipboard` + `CF_UNICODETEXT`（UTF-16） | `UIPasteboard` |
| 家目录 `~/.config` | `%APPDATA%`、`%USERPROFILE%` | App 沙盒内的容器目录 |
| 防火墙 `iptables`/`nft` | Windows 防火墙，按「专用/公用网络」 | 系统弹窗：本地网络、Bonjour |
| 直接跑二进制 | 可直接跑 `.exe`，但注入要已登录桌面会话 | 必须签名，装到模拟器或真机 |
| 字符串默认 UTF-8 | Win32 宽字符 API 用 UTF-16（`wchar_t` / `u16`） | Swift `String` 是 Unicode；过 FFI 时转 UTF-8 C 字符串 |

RemoteD 的策略是：**协议、握手、文件传输全部放在 Rust 核心里写一次**。平台差异被压到两处：

1. 被控端 `Backend`：Linux `uinput` / Windows `SendInput` / macOS `CGEvent`
2. 控制端 UI：桌面 `egui`、iOS `SwiftUI`、Android 原生界面

iOS **没有** `Backend` 实现。`platform/mod.rs` 里只有 macos / linux / windows 三个模块。iOS 编译核心库时走的是「没有系统注入后端」这条路，App 只调用 `ffi` 里的控制端函数。

```
控制端 iOS App (SwiftUI)
        │  C ABI：remoted_client_start / remoted_mouse_move ...
        ▼
   libremoted_core.a     ← 同一套协议、HMAC、文件分块
        │  TCP 47820
        ▼
被控端 Windows
   Backend = WindowsBackend
        │  SendInput / SetCursorPos / OpenClipboard
        ▼
   已登录的 Windows 桌面会话
```

---

## 1. 这个工程里，两个平台各自干什么

| | Windows | iOS |
|---|---|---|
| 角色 | 控制端 + 被控端 | 只能控制端 |
| 原因 | 桌面系统允许合成输入 | 系统禁止第三方 App 注入触摸/按键 |
| UI | `rust/gui`（egui，和 macOS/Linux 同一套） | `rust/mobile/ios/RemoteD/RemoteDApp.swift` |
| 核心怎么接上 | GUI 直接 `use remoted_core` | Swift `@_silgen_name` 调 C 函数 |
| 发现设备 | Rust `mdns-sd` 发/收多播 | 沙盒限制原始多播，改用系统 Bonjour（`NSNetServiceBrowser`） |
| 发布物 | `ui-packages/remoted-gui-windows-x64.exe` | `ui-packages/RemoteD-ios.app`（需 Xcode 装到设备） |

建议先建立这个分工，再往下读 API。后面所有细节都是在解释：**为什么 Windows 要碰 Win32，为什么 iOS 要碰 Swift + 签名 + 沙盒。**

---

## 2. Windows：把 Linux 习惯翻译过去

### 2.1 工具链：MSVC、MinGW、Cargo target

Linux 上你通常 `gcc hello.c -o hello`。Windows 上有两套常见 C 工具链：

- **MSVC**（微软官方）：编译器 `cl.exe`，链接器 `link.exe`，配套 Windows SDK。Rust 目标名是 `x86_64-pc-windows-msvc`。
- **MinGW / windows-gnu**：用 GCC 风格工具链产出 `.exe`。本仓库 `rust/gui/target/` 下能看到 `x86_64-pc-windows-gnu`，说明桌面 GUI 曾经用这条路交叉编过。

本工程日常这样分工：

```bash
# 在 Mac 上只能做类型检查，提前发现「用了只在 Windows 存在的 API」
cd rust
cargo check --release --target x86_64-pc-windows-msvc --lib

# 真正能跑的 .exe，要在 Windows 主机（或 CI 的 Windows runner）上编
# 产物类似 rust/dist/remoted-windows-x64.exe、remoted-gui.exe
```

`cargo check --target ...` **不会**替你准备好可运行的 Windows 二进制。链接阶段需要目标平台的系统库（`user32`、`kernel32`）。这和 Linux 交叉编译要 sysroot 是同一类问题。

Windows 可执行文件没有「可执行位」这一说：扩展名 `.exe` 决定它是程序。动态库是 `.dll`，导入库是 `.lib`（MSVC）或 `.a`（MinGW）。本工程的 Windows 后端没有自己做 DLL，而是直接 `#[link(name = "user32")]`，让链接器去系统库里找 `SendInput`。

### 2.2 调用约定：`extern "C"` 换成 `extern "system"`

Linux C 代码里你写：

```c
extern int ioctl(int fd, unsigned long req, ...);
```

Windows 后端在 `rust/src/platform/windows.rs` 里写：

```52:66:rust/src/platform/windows.rs
#[link(name = "user32")]
extern "system" {
    fn SendInput(cInputs: u32, pInputs: *const INPUT, cbSize: i32) -> u32;
    fn GetSystemMetrics(nIndex: i32) -> i32;
    fn SetProcessDPIAware() -> i32;
    fn MapVirtualKeyW(uCode: u32, uMapType: u32) -> u32;
    fn OpenClipboard(hWndNewOwner: HWND) -> i32;
    // ...
}
```

要点：

- `user32.dll`：窗口、输入、剪贴板、光标。相当于「用户态 GUI/输入子系统」。
- `kernel32.dll`：内存、进程、错误码。`GlobalAlloc` / `GetLastError` 在这里。
- `extern "system"`：在 Windows 上等于 stdcall/微软 x64 调用约定；在 Linux 上会退化成 C 约定。跨平台 FFI 时不要随手写成 `extern "C"`。
- 函数名带 `W` 的是宽字符版（UTF-16），例如 `MapVirtualKeyW`。不带后缀或带 `A` 的是旧 ANSI 版。新代码走 `W`。
- `HANDLE`、`HWND` 在本文件里就是 `*mut c_void`。它们是内核对象的不透明句柄，类似你把 `fd` 想成「整数把手」，只是 Windows 用指针宽度的值。

`#![allow(non_snake_case)]` 是因为 Win32 结构体字段本来就是 `dwFlags`、`wVk` 这种匈牙利命名。读微软文档时按原名搜即可。

### 2.3 输入注入：`/dev/uinput` 对上 `SendInput`

Linux 被控端（`linux.rs`）打开 `/dev/uinput`，用 `ioctl` 声明自己是虚拟键鼠，再 `write` 一串 `input_event`。

Windows 没有对应的设备节点。做法是填一个 `INPUT` 结构，调用 `SendInput`，让系统把事件送进当前桌面会话。

`INPUT` 在 C 里是带 union 的：

```c
typedef struct tagINPUT {
    DWORD type;          // INPUT_MOUSE=0, INPUT_KEYBOARD=1
    union {
        MOUSEINPUT mi;
        KEYBDINPUT ki;
        HARDWAREINPUT hi;
    };
} INPUT;
```

x64 上 `type` 后面有 4 字节填充，union 从偏移 8 开始。本工程的鼠标路径用 Rust 结构体表达了这一点：

```10:33:rust/src/platform/windows.rs
#[repr(C)]
struct MOUSEINPUT {
    dx: i32,
    dy: i32,
    mouseData: u32,
    dwFlags: u32,
    time: u32,
    dwExtraInfo: usize,
}
// ...
struct INPUT {
    ty: u32,
    _pad: u32,
    mi: MOUSEINPUT,
}
```

键盘路径更值得盯着看。注释里写了一次真实踩坑：如果按「紧挨着 `type` 往后写」去填 `KEYBDINPUT`，字段会整体错 4 字节，Windows 看到 `dwFlags=0`、`wScan=0`，按键被丢掉。所以键盘事件是按字节手工铺进缓冲区的：

```114:132:rust/src/platform/windows.rs
        // INPUT with KEYBDINPUT overlaid: ty, pad, then KEYBDINPUT (wVk, wScan, dwFlags, time, dwExtraInfo)
        let inp = INPUT {
            ty: INPUT_KEYBOARD,
            _pad: 0,
            mi: MOUSEINPUT { dx: 0, dy: scan as i32, mouseData: flags, dwFlags: 0, time: 0, dwExtraInfo: 0 },
        };
        // INPUT on x64: type @0, padding @4, union @8; KEYBDINPUT = wVk@0, wScan@2, dwFlags@4, time@8, pad@12, dwExtraInfo@16.
        // So in INPUT: wVk @8, wScan @10, dwFlags @12, time @16, pad @20, dwExtraInfo @24.
        // (Writing them right after `type` shifted everything by 4 bytes -> Windows saw dwFlags=0/wScan=0 and dropped the key.)
        let mut buf = [0u8; INPUT_SIZE];
        buf[0..4].copy_from_slice(&INPUT_KEYBOARD.to_le_bytes());
        buf[8..10].copy_from_slice(&0u16.to_le_bytes()); // wVk (0 when sending scan codes)
        buf[10..12].copy_from_slice(&scan.to_le_bytes()); // wScan
        buf[12..16].copy_from_slice(&flags.to_le_bytes()); // dwFlags
```

这就是 Windows 底层开发的日常：文档、头文件、对齐、调用约定，四处都要对上。Linux 的 `struct input_event` 相对规矩，不容易在填充上 silently 失败。

### 2.4 鼠标：相对移动为什么改成了绝对定位

协议里的 `MouseMove { dx, dy }` 是相对位移。Linux 后端把它写成 `REL_X` / `REL_Y`。

Windows 上如果用 `MOUSEEVENTF_MOVE` 发相对位移，会经过「提高指针精确度」（指针加速）。触控板那种很小的 delta 容易被吃掉，远端光标一顿一顿。所以 `mouse_move` 自己累加坐标，再 `SetCursorPos`：

```238:246:rust/src/platform/windows.rs
    fn mouse_move(&mut self, dx: i32, dy: i32) {
        self.cx = (self.cx + dx).clamp(0, self.w as i32 - 1);
        self.cy = (self.cy + dy).clamp(0, self.h as i32 - 1);
        // Absolute positioning: relative MOUSEEVENTF_MOVE is subject to Windows
        // pointer acceleration ("Enhance pointer precision") and loses small
        // trackpad deltas, which makes remote cursor motion feel choppy.
        unsafe {
            SetCursorPos(self.cx, self.cy);
        }
    }
```

另外两件 Windows 特有的事：

- `SetProcessDPIAware()`：不声明的话，高分屏上 `GetSystemMetrics(SM_CXSCREEN)` 可能拿到被系统缩放后的逻辑分辨率，光标会走不到屏幕边缘。
- 滚轮单位是 `WHEEL_DELTA = 120`。`wheel()` 里把协议的 `dy` 乘 120 再塞进 `mouseData`。

屏幕尺寸用 `GetSystemMetrics(0/1)`，对应主显示器宽高。多显示器、负坐标副屏是后续可以加深的题目；当前实现按主屏处理。

### 2.5 键盘：HID → VK → 扫描码

协议统一用 USB HID usage（和操作系统无关）。Windows 后端分三步：

1. `keys::hid_to_vk`：HID 转 Virtual-Key，例如 `A` 是 `0x41`，左 Ctrl 是 `0xA2`，左 Win 是 `0x5B`。
2. `MapVirtualKeyW(vk, 0)`：VK 转扫描码。扫描码描述的是「键盘上的物理位置」。
3. `SendInput` 带 `KEYEVENTF_SCANCODE`。部分键还要 `KEYEVENTF_EXTENDEDKEY`（方向键、右 Ctrl、右 Alt、Win 键等），见 `keys::vk_is_extended`。

为什么绕扫描码？因为 VK 受键盘布局影响，扫描码更接近「按下了哪颗键」。远程控制要的是按键本身，布局留给被控端系统处理。

文字输入走另一条路：`KEYEVENTF_UNICODE`。这时 `wScan` 里放的是 UTF-16 码元，和当前键盘布局无关，中文、emoji 都能打进去。旧方案「写剪贴板再 Ctrl+V」会和剪贴板恢复抢跑，已经弃用。

```136:151:rust/src/platform/windows.rs
    /// Send one UTF-16 code unit as a Unicode keyboard event (layout-independent, any char).
    fn send_unicode(&self, unit: u16, down: bool) {
        let mut flags = KEYEVENTF_UNICODE;
        if !down {
            flags |= KEYEVENTF_KEYUP;
        }
        // ...
        buf[10..12].copy_from_slice(&unit.to_le_bytes()); // wScan = UTF-16 unit
```

Linux 对照：evdev 键码同样是「物理键」；Unicode 文本在 Linux 后端往往要靠布局或剪贴板，Windows 反而提供了直接的 Unicode 注入开关。

### 2.6 剪贴板：全局锁 + UTF-16

Linux 后端调外部命令 `xclip` / `wl-paste`。Windows 剪贴板是系统全局的，API 是一套「打开 → 取句柄 → 锁内存 → 关闭」：

```
OpenClipboard(NULL)
GetClipboardData(CF_UNICODETEXT)   // 13，Unicode 文本
GlobalLock(handle)                 // 得到 wchar_t*
... 读到 L'\0' ...
GlobalUnlock
CloseClipboard
```

写入时自己 `GlobalAlloc(GMEM_MOVEABLE)`，把 UTF-16 拷进去，再 `SetClipboardData`。成功后这块内存归系统所有，失败才 `GlobalFree`。`OpenClipboard` 可能被别的进程占着，所以写入会重试大约 20 次、每次隔 10ms。

对 Linux 开发者，这里有三处不习惯：

- 文本是 UTF-16，以 `0` 结尾，不是 UTF-8。
- 内存用的是历史 API `GlobalAlloc`，不是 `malloc`。
- 剪贴板是独占打开的，用完必须 `CloseClipboard`，否则别的程序会卡住。

### 2.7 桌面 GUI 在 Windows 上多出来的几行

`rust/gui` 三个桌面平台共用。Windows 特有的处理很少，但每一处都对应一个平台事实：

**1. 藏掉控制台窗口。** GUI 程序默认仍可能弹出黑框。Release 构建加上：

```1:2:rust/gui/src/main.rs
// Hide the console window on Windows: the desktop app is a GUI, not a console program.
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]
```

Debug 仍保留控制台，方便看 panic。这相当于 Linux 上你不会给 GUI 程序再开一个 xterm，只是 Windows 的开关写在可执行文件头里。

**2. 选文件对话框。** 没有统一的 POSIX 对话框。Windows 分支临时拉起 PowerShell，用 WinForms 的 `OpenFileDialog`：

```1380:1392:rust/gui/src/main.rs
    #[cfg(target_os = "windows")]
    {
        let ps = "Add-Type -AssemblyName System.Windows.Forms; \
            $f = New-Object System.Windows.Forms.OpenFileDialog; \
            $f.InitialDirectory = [Environment]::GetFolderPath('UserProfile'); \
            $f.Title = '选择要发送的文件'; \
            if ($f.ShowDialog() -eq 'OK') { $f.FileName }";
        let out = std::process::Command::new("powershell")
            .args(["-NoProfile", "-STA", "-Command", ps])
```

`-STA` 是因为 WinForms 对话框要求单线程套间（COM 线程模型）。Linux 上对应的是 `zenity` / `kdialog`。

**3. 配置目录。** Linux 用 `~/.config/remoted`，Windows 用 `%APPDATA%\RemoteD`（一般是 `C:\Users\<你>\AppData\Roaming\RemoteD`）。家目录环境变量是 `USERPROFILE`，命令行默认下载目录因此写成：

```158:160:rust/src/bin/remoted.rs
                download_dir: arg_val(&args, "--dir").map(PathBuf::from).unwrap_or_else(|| {
                    let home = std::env::var("HOME").or_else(|_| std::env::var("USERPROFILE")).unwrap_or_else(|_| ".".into());
                    PathBuf::from(home).join("Downloads").join("remoted")
```

**4. 中文字体。** egui 默认字体不含汉字。Windows 上去 `C:\Windows\Fonts\msyh.ttc`（微软雅黑）等路径找。Linux 找 Noto CJK / 文泉驿。

**5. 路径分隔符。** Windows 接受 `\`，也接受 `/`。写死路径时用 `C:\\Windows\\Fonts\\...`。协议里清洗文件名时，`safe_file_name` 同时处理 `/` 和 `\`，避免 `C:\Users\a.txt` 这种名字逃出下载目录。

### 2.8 权限、会话、防火墙

Linux 被控端卡在 `/dev/uinput` 和当前 `DISPLAY`。Windows 被控端卡在另外三件事：

1. **必须有已登录的交互桌面。** `SendInput` 打进当前会话。锁屏、未登录、服务会话（Session 0）里，注入会失败或打到错误的桌面。
2. **防火墙。** 监听 `0.0.0.0:47820` 之后，Windows 防火墙默认可能拦入站。首次弹窗要允许「专用网络」。这和 Linux 上你自己加 `nft` 规则是同一层问题，只是 Windows 用图形提示 + 网络配置文件（专用/公用）来管。
3. **普通用户就能注入本会话的输入。** 不需要 root。这点和 Linux 要 uinput 权限不同，也和 macOS 要「辅助功能」不同。

远程启动脚本在 `scripts/start-windows-rust.ps1`：用 PowerShell 找 `remoted.exe`，后台拉起 `server`，日志写到 `%TEMP%\remoted.log`。停止脚本就是 `Get-Process remoted | Stop-Process`。把它们当成「Windows 版的 start-linux-rust.sh」来读即可。

### 2.9 在 Windows 上怎么跑、怎么查

把 `remoted-gui.exe` 和 `remoted-windows-x64.exe` 放到同一目录：

```powershell
.\remoted-gui.exe
.\remoted-windows-x64.exe server --password remoted --name windows-30
```

连不上时按这个顺序：

1. 两台机器是否同一局域网。
2. 被控端是否在听 47820：`netstat -an | findstr 47820`。
3. 控制端 `nc -vz <ip> 47820`（或 PowerShell `Test-NetConnection <ip> -Port 47820`）。
4. 防火墙是否放行专用网络。
5. 密码是否一致（默认 `remoted`）。
6. 鼠标能动但键盘没反应：先确认被控端是带扫描码/Unicode 注入的版本；再确认会话未锁屏。

---

## 3. iOS：App 是沙盒里的签名包

### 3.1 和 Linux 进程最大的差别

Linux 上你编译出 `a.out`，`chmod +x`，就能跑。iOS 上一个能装到手机里的东西必须同时满足：

- 它是一个 **App Bundle**：目录 `RemoteD.app`，里面有可执行文件、`Info.plist`、资源、图标。
- `Info.plist` 声明身份、权限文案、支持的方向。
- 整个包被 **代码签名**。真机还要匹配开发者证书和设备。
- 进程活在 **沙盒** 里：默认碰不到别的 App 的文件，也不能随便用多播、蓝牙、局域网。

所以 iOS 开发的日常是：改 Swift → Xcode 编译链接 → 签名 → 装到模拟器或 iPhone → 在系统弹窗里授权。命令行对应物是 `xcodebuild`，不是 `make && ./a.out`。

本工程最低系统版本是 iOS 15，架构是 `arm64`，Bundle ID 是 `com.remoted.app`。这些写在 `rust/mobile/ios/RemoteD.xcodeproj/project.pbxproj` 里。

### 3.2 工程里有哪些文件

```
rust/mobile/ios/
  RemoteD.xcodeproj/project.pbxproj   Xcode 工程（相当于一份很啰嗦的构建描述）
  RemoteD/
    RemoteDApp.swift                  全部 UI + FFI 声明 + 触摸板 + Bonjour
    RemoteDBridge.h                   C 头文件，列出 Rust 导出函数
    Info.plist                        App 身份与权限说明
    Libs/libremoted_core.a            cargo 编出来的静态库
    Assets.xcassets                   图标等资源
```

Linux 对照：`.xcodeproj` 像一份 IDE 专用的 Makefile；`Info.plist` 像桌面文件 + 权限清单；`.a` 就是你熟悉的静态库。

当前工程把 `SWIFT_OBJC_BRIDGING_HEADER` 指到了 `RemoteDBridge.h`，同时 Swift 里又用 `@_silgen_name` 直接声明了同名 C 函数。实际调用走的是后者。头文件的价值是：**给人看、给以后改成正规 bridging 时用**。读代码时以 `lib.rs` 末尾的 `#[no_mangle] pub extern "C" fn` 为准。

### 3.3 为什么 iOS 只能当控制端

iOS 不向第三方 App 提供「注入触摸/按键到系统」的公开 API。辅助功能类注入受严格限制，也不适合做通用远程被控。所以：

- iOS App 只调用 `remoted_client_start`、`remoted_mouse_move` 这类控制端 FFI。
- 它从不构造 `WindowsBackend` / `LinuxBackend`。
- 手机上的触摸被翻译成协议里的鼠标事件，真正注入发生在被控电脑上。

这和 Android 相同。差别在外壳语言：iOS 用 Swift，Android 用 Java + JNI。

### 3.4 Swift / SwiftUI，用 C 程序员的眼睛看

`RemoteDApp.swift` 一个文件干了四件事：调 Rust、画界面、处理触摸、做 Bonjour 发现。

**入口。** `@main struct RemoteDApp: App` 相当于 `main()`。`WindowGroup { ContentView() }` 创建窗口和根视图。

**声明式 UI。** SwiftUI 描述「界面是什么」，状态变了系统重绘。这和 egui 的立即模式更像，和 GTK 的「先创建控件再改属性」不同。`@State`、`@Published`、`@StateObject` 是状态容器：值一变，相关视图刷新。

**还留着 UIKit。** 触摸板用 `UIViewRepresentable` 包了一层 `UIView`，因为多指 `touchesBegan/Moved/Ended` 在 UIKit 里更直接。文件选择用 `UIDocumentPickerViewController`。SwiftUI 负责页面结构，精细输入仍回到 UIKit。对 C 程序员：这类似「主逻辑用新框架，热路径调用旧的 C API」。

**主线程规则。** 所有 UI 更新必须在主线程。Rust 回调可能来自网络线程，所以 C 回调里先把字节拷成 `String`，再 `DispatchQueue.main.async` 切回主线程改 `@Published`。连接本身是阻塞的 `remoted_client_start`，所以放到 `DispatchQueue.global` 后台队列，避免卡住界面。

```250:258:rust/mobile/ios/RemoteD/RemoteDApp.swift
        DispatchQueue.global(qos: .userInteractive).async {
            let rc = h.withCString { hp in pw.withCString { pp in remoted_client_start(hp, p, pp, self.cb) } }
            DispatchQueue.main.async {
                self.connecting = false
                if rc != 0 {
                    self.connected = false
                    if self.lastEvent.isEmpty { self.lastEvent = "连接失败：请确认地址、端口和密码，且对方已启动被控" }
                }
            }
        }
```

`withCString` 保证 Swift `String` 在调用期间以 UTF-8 `const char*` 形式存在。这就是「Swift 字符串 → C 字符串」的标准写法，对应你在 C 里传 `s.c_str()`。

### 3.5 FFI：静态库 + C ABI

`rust/Cargo.toml` 把核心库编成三种形态：

```8:10:rust/Cargo.toml
[lib]
name = "remoted_core"
crate-type = ["rlib", "staticlib", "cdylib"]
```

- `rlib`：给桌面 GUI 当 Rust 依赖。
- `staticlib`：给 iOS，产出 `libremoted_core.a`。
- `cdylib`：给 Android，产出 `libremoted_core.so`。

iOS 侧链接方式：Xcode 的 Frameworks 阶段加入 `libremoted_core.a`，`LIBRARY_SEARCH_PATHS` 指向 `RemoteD/Libs`，`OTHER_LDFLAGS` 再加 `-lc++`（Rust 标准库在 Apple 平台会用到 C++ ABI）。

Swift 声明长这样：

```4:8:rust/mobile/ios/RemoteD/RemoteDApp.swift
// Rust core FFI (see RemoteDBridge.h). iOS is controller-only: it never injects input locally.
typealias RemotedEventCb = @convention(c) (UInt32, Int64, Int64, UnsafePointer<UInt8>?, Int) -> Void

@_silgen_name("remoted_client_start")
func remoted_client_start(_ host: UnsafePointer<CChar>, _ port: UInt16, _ password: UnsafePointer<CChar>, _ cb: RemotedEventCb?) -> Int32
```

和 C 的对应关系：

| Swift | C / Rust |
|---|---|
| `UnsafePointer<CChar>` | `const char *` |
| `Int32` / `UInt16` / `UInt8` | `int32_t` / `uint16_t` / `uint8_t` |
| `@convention(c)` 函数指针 | `void (*)(uint32_t, int64_t, int64_t, const uint8_t *, size_t)` |
| `UnsafeMutablePointer<CChar>?` | `char *`，用完要 `remoted_free_string` |

事件回调的约定写在 `lib.rs`：

- `ty=1` 已连接，`a/b` 是远端屏幕宽高
- `ty=2` 断开，字符串是原因
- `ty=3` 剪贴板文本
- `ty=4` 文件进度
- `ty=5` 文件结果

`remoted_client_start` **会阻塞**到断开或 `remoted_stop`。所以 UI 线程绝对不能直接调它。

内存规则和 C 一样：`remoted_discover_list` / `remoted_version` 返回的指针由 Rust 分配，调用方必须 `remoted_free_string`。回调里的 `ptr/len` 只在回调期间有效，必须当场拷走。

### 3.6 沙盒如何改变「发现设备」和「选文件」

**局域网权限。** iOS 14 以后，访问本地网络要用户点允许。`Info.plist` 必须写：

```15:16:rust/mobile/ios/RemoteD/Info.plist
    <key>NSLocalNetworkUsageDescription</key><string>RemoteD connects to your computer on the local network.</string>
    <key>NSBonjourServices</key><array><string>_remoted._tcp</string></array>
```

没有这两项，系统可能直接不弹窗，表现成「怎么都发现不了、也连不上」。

**为什么不用 Rust 的 mDNS。** 桌面端用 `mdns-sd` 自己收多播。iOS App 沙盒对原始多播限制很严，所以 `RemoteDApp.swift` 里单独写了 `BonjourDiscovery`：走系统的 `NSNetServiceBrowser`，服务类型 `_remoted._tcp.`。解析出 IPv4、端口、TXT 记录里的 `name` / `platform` / `role`，只把 `role=target` 的机器放进列表。

这是移动开发的常见模式：**协议仍是标准 mDNS/DNS-SD，收发包交给系统服务，App 只拿结果。**

**选文件。** Linux 上路径就是路径。iOS 上用户选中的文件往往在沙盒外，系统给你一个临时 URL，还可能带 security scope。发送前要：

```263:267:rust/mobile/ios/RemoteD/RemoteDApp.swift
    func sendFile(url: URL) {
        let ok = url.startAccessingSecurityScopedResource()
        url.path.withCString { _ = remoted_send_file($0) }
        if ok { url.stopAccessingSecurityScopedResource() }
        lastEvent = "正在上传 \(url.lastPathComponent)"
    }
```

`UIDocumentPickerViewController(..., asCopy: true)` 会先复制一份到 App 可访问的位置，降低权限麻烦。

**剪贴板。** 收到远端剪贴板后写 `UIPasteboard.general.string`。iOS 对后台读剪贴板有提示和限制；本 App 在前台控制时写入，路径比较短。

**配置。** 地址、端口、密码存在 `UserDefaults`，相当于这个 App 私有的小型键值存储，类似「沙盒里的一份配置文件」。

### 3.7 触摸板如何变成鼠标协议

`TouchPad.PadView` 打开 `isMultipleTouchEnabled`，自己解释手势：

| 手指动作 | 发出的 FFI |
|---|---|
| 单指拖动 | `remoted_mouse_move`，位移乘 1.6 |
| 单指短促轻点且几乎没移动 | 左键按下+抬起 |
| 长按 0.45s | 左键按下，抬手时抬起（拖动） |
| 双指滑动 | `remoted_wheel` |
| 界面上的「右键」按钮 | `remoted_mouse_button(1, …)` |

坐标是 UIView 点（point），再量化成 `i32` 发给协议。被控端不关心事件来自手指还是鼠标，只看到 `MouseMove` / `MouseButton` / `Wheel`。

文字栏把字符串交给 `remoted_text`；Esc 直接发 HID `0x29` 的按下/抬起。键盘快捷键在手机上被收成「发文本 + 少量功能键」。

### 3.8 签名、模拟器、真机

构建分两步，顺序不能反：

```bash
cd rust

# 1. 先编出对应架构的静态库，拷进 Xcode 工程
cargo build --release --target aarch64-apple-ios --lib          # 真机
# cargo build --release --target aarch64-apple-ios-sim --lib    # Apple Silicon 模拟器
cp target/aarch64-apple-ios/release/libremoted_core.a mobile/ios/RemoteD/Libs/

# 2. 再让 Xcode 编译 Swift、链接 .a、打包
xcodebuild -project mobile/ios/RemoteD.xcodeproj -scheme RemoteD \
  -destination 'generic/platform=iOS' build
```

真机和模拟器的 `.a` **不能混用**。CPU 都是 arm64，但 ABI / 目标三元组不同：`aarch64-apple-ios` 对 `iphoneos`，`aarch64-apple-ios-sim` 对模拟器。混用的典型症状是链接失败，或装上之后 dyld/架构报错。

当前 `project.pbxproj` 里 `CODE_SIGNING_ALLOWED = NO`，适合先确认能编过。要装到自己的 iPhone：

1. 用 Xcode 打开 `RemoteD.xcodeproj`。
2. Signing & Capabilities 勾选自动签名，选自己的 Apple ID 团队。
3. 选中真机，Run。
4. 首次安装后，到 iPhone「设置 → 通用 → VPN 与设备管理」信任开发者。
5. 打开 App，允许「本地网络」。

免费 Apple ID 可以真机调试，但证书有效期短，也不能走 App Store 分发。这和 Linux 上「自己编自己跑」差别很大：iOS 把「谁有权在这台设备上执行代码」做成了系统级门槛。

模拟器能验证 UI、FFI、Bonjour 列表；真正的局域网互通、权限弹窗、性能，以真机为准。模拟器走的是 Mac 的网络栈，和手机 Wi-Fi 不是一回事。

### 3.9 iOS 上怎么查问题

| 现象 | 先看什么 |
|---|---|
| Xcode 链接报找不到 `_remoted_client_start` | `Libs/libremoted_core.a` 是否刚从对应 target 拷过来；是否拿模拟器库去链真机 |
| App 能开，设备列表一直空 | 是否允许了本地网络；被控端是否在广播 `_remoted._tcp`；`Info.plist` 是否声明了 Bonjour 服务 |
| 能发现但连接失败 | 手填 IP:47820；被控端防火墙；密码 |
| 一点「开始控制」界面卡死 | 是否把阻塞的 `remoted_client_start` 放到了主线程（当前代码已放到后台队列） |
| 选了文件但远端没收到 | security-scoped URL 是否在发送期间保持可访问；路径是否传给了 `remoted_send_file` |
| 改了 Rust 但 App 行为没变 | 是否重新 `cargo build` 并覆盖了 `Libs/` 里的 `.a`，再重新 xcodebuild |

---

## 4. 一张对照表：同一件事，三端怎么做

| 事情 | Linux | Windows | iOS |
|---|---|---|---|
| 本工程角色 | 控制 + 被控 | 控制 + 被控 | 只控制 |
| 注入鼠标 | `uinput` `REL_X/Y` | `SetCursorPos`（绝对） | 不注入，只发协议 |
| 注入按键 | evdev `KEY_*` | VK → 扫描码 → `SendInput` | 不注入 |
| 注入文字 | 布局/按键序列 | `KEYEVENTF_UNICODE`（UTF-16） | 发 `Text` 消息 |
| 剪贴板 | `xclip` / `wl-clipboard` | `OpenClipboard` + UTF-16 | `UIPasteboard` |
| 设备发现 | `mdns-sd` | `mdns-sd` | 系统 Bonjour |
| 配置位置 | `~/.config/remoted` | `%APPDATA%\RemoteD` | `UserDefaults` |
| 默认收文件目录 | `~/Downloads/remoted` | `%USERPROFILE%\Downloads\remoted` | 控制端只负责上传 |
| 权限门槛 | `/dev/uinput`、显示服务器 | 防火墙、已登录桌面 | 签名、本地网络、沙盒 |
| 字符串过 FFI | 通常 UTF-8 | Win32 宽字符 UTF-16 | Swift String ↔ UTF-8 `char*` |
| 构建入口 | `cargo build` | Windows 上 `cargo build` | `cargo build --lib` + `xcodebuild` |
| 发布形态 | 可执行文件 | `.exe` | 签名后的 `.app` |

---

## 5. 建议阅读顺序（按文件，不要按目录扫）

按这个顺序读，每次只打开一个文件，对照上一节的表：

1. `rust/src/platform/mod.rs`  
   看 `Backend` trait，以及 `try_system_backend` 如何按 `target_os` 挑选实现。确认 iOS 不在列表里。

2. `rust/src/platform/linux.rs` 开头  
   用你最熟的 uinput 当基准。

3. `rust/src/platform/windows.rs`  
   对照第 2 节：`SendInput`、`INPUT` 对齐、`SetCursorPos`、剪贴板、Unicode 文本。

4. `rust/src/platform/keys.rs` 里的 `hid_to_vk` / `vk_is_extended`  
   理解「协议 HID」和「Windows VK」的翻译层。

5. `rust/src/lib.rs` 从 `// C ABI for mobile` 开始  
   把每个 `remoted_*` 函数和 `RemoteDBridge.h` 对上。

6. `rust/mobile/ios/RemoteD/RemoteDBridge.h`  
   当作普通 C 头文件读。

7. `rust/mobile/ios/RemoteD/Info.plist`  
   只看 Bundle、本地网络、Bonjour 三项。

8. `rust/mobile/ios/RemoteD/RemoteDApp.swift`  
   按块读：FFI 声明 → `BonjourDiscovery` → `RemoteClient.connect` → `TouchPad` → `ContentView`。不必一次读完 SwiftUI 细节。

9. `rust/gui/src/main.rs` 顶部的 `windows_subsystem`，以及 `pick_file_native` 的 Windows 分支  
   看桌面 GUI 为 Windows 打的补丁。

10. `rust/gui/src/config.rs` 的 `config_dir`  
    看三个桌面平台的配置路径。

---

## 6. 动手练习（由浅入深）

每题都只动一个平台的一小块，做完能在行为上看到差别。

**Windows**

1. 在 `windows.rs` 的 `WindowsBackend::new` 里临时 `println` 出 `GetSystemMetrics` 的宽高。到 Windows 上跑 `server --dry-run` 以外的真后端，确认 DPI 感知前后数值是否变化（可先注释掉 `SetProcessDPIAware` 对比）。
2. 读 `send_vk` 的字节布局，在纸上画出 x64 `INPUT` 的 0–31 字节。这是以后自己绑 Win32 API 的基本功。
3. 用 `--dry-run` 在任意机器上看协议；再到 Windows 真机看同样的按键是否进了记事本。把「协议对了」和「注入成功了」分开验证。

**iOS**

1. 只改 `Info.plist` 里的 `CFBundleDisplayName`，重新 xcodebuild，确认这是「改 plist = 改系统看到的 App 名字」。
2. 在 `RemoteClient.handle` 里给 `ty==1` 加一行日志，确认回调已经回到主线程（Xcode 控制台）。
3. 故意不拷贝新的 `.a` 就改一个 Rust FFI 函数签名，观察链接错误。再按正确顺序重编，体会「静态库是一份快照」。
4. 真机上关掉本地网络权限，看发现和手填 IP 分别会怎样。这能分清「Bonjour 被拦」和「TCP 被拦」。

**两边一起**

用 iPhone 控制一台 Windows 被控端：手机拖动 → 协议 `MouseMove` → Windows `SetCursorPos`。把这条路径上的文件按顺序走一遍，iOS 和 Windows 的边界就清楚了。

---

## 7. 你接下来可以忽略什么

为了把注意力放在平台本身，这些先不用深挖：

- SwiftUI 的动画、Liquid Glass 注释：当前实现是扁平配色，和平台机制无关。
- `project.pbxproj` 的全部字段：会打开工程、改签名、确认链接了 `.a` 就够。
- Windows COM / WinRT / UWP：本工程走的是经典 Win32（user32/kernel32）+ 必要时拉 PowerShell。
- 在 Mac 上交叉出「可直接发给用户的 Windows GUI 安装包」：能 `cargo check` 即可；正式 `.exe` 以 Windows 构建为准。

把第 5 节的文件读完，再做第 6 节里各一道题，你就已经能在这两个平台上独立改 RemoteD 的平台相关代码了。
