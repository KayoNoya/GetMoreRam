# Get More Ram（Apple 登录修复版）

基于 [hugeBlack/GetMoreRam](https://github.com/hugeBlack/GetMoreRam) 的非官方修复分支。它封装了 [SideSign](https://github.com/SideStore/SideSign)，无需使用 Xcode 即可为侧载应用开启 **「提高内存上限（Increased Memory Limit）」** 权限。

## 下载与安装

前往本仓库的 [Releases 页面](https://github.com/cuipisi/GetMoreRam/releases/tag/nightly) 下载最新构建的 `GetMoreRam.ipa`（也可直接点击 [GetMoreRam.ipa 直链下载](https://github.com/cuipisi/GetMoreRam/releases/download/nightly/GetMoreRam.ipa)），然后使用 **SideStore**、**AltStore** 或 **iLoader** 签名安装到设备上。

## 使用方法

1. 侧载安装本应用（GetMoreRam）。
2. 打开应用进入 **Settings**，登录你用于签名目标应用的 Apple ID 账号。
3. 切换到 **App IDs** 页面。
4. 点击 **Refresh** 刷新 App ID 列表。
5. 点击你想要开启「提高内存上限」的应用。
6. 点击 **Add Increased Memory Limit**。
7. 回到 SideStore / AltStore 重新安装该应用，使新权限生效。
8. 返回 GetMoreRam 点击 **Check** 检查是否已成功开启「Increased Memory Limit」。

> **提示**
> - 如果你之前在 GetMoreRam 中手动修改过 Anisette 设置，请在登录前先到 **Settings → Anisette Server Settings** 点击 **Reset to Defaults** 恢复默认设置。
> - 也支持直接导入 **SideStore 0.6.4+** 导出的 `.sideconf` 账号文件（包括加密格式），导入后本分支会优先沿用该身份尝试登录。

## 本分支做了哪些改动

### 1. 同步 Apple 登录修复

同步了 [itzzArshad/livecontainer-sidestore-fix](https://github.com/itzzArshad/livecontainer-sidestore-fix)（v1.0.1）的修复方案，重试策略移植自 [barismd/BariStore](https://github.com/barismd/BariStore)（MIT 协议，见 `LICENSE-BariStore`）：

- **`-20970` 修复**：在密码交换（`init` / `complete`）请求中自动附加 `X-Apple-I-Client-Bundle-Id` 和 `X-Apple-Client-App-Name` 请求头，并保持 GrandSlam `User-Agent` 为默认值，使 SideSign 自动使用当前 Anisette 身份对应的 `User-Agent`。
- **`503` 修复**：默认使用 Apple 接受的 `<Mac OS X;...>` 设备描述字符串，并将旧配置或服务器返回的 `<macOS;...>` 自动规范化为 `<Mac OS X;...>`。
- **`-29004` 修复**：初始化新身份时附加占位序列号 `C02000000000`（若连续被拒两次则自动回退到不发送序列号），并在最多 **2 台服务器**、每台最多 **20 个新身份**之间自动重试。
- **服务器调度与账号保护**：
  - 自动从 SideStore 服务器列表（`servers.sidestore.io/servers.json`）拉取活跃服务器并按偏好顺序排列。
  - 自动跳过宕机、超时或使用 Android ADI 库的服务器。
  - 移除 v3 `get_headers` 请求失败时静默回退到旧版 v1 共享身份的行为，避免触发 Apple 会话异常。
  - 遇到密码错误、请求限流（429）、账号锁定或手动取消时立即停止重试，避免反复尝试带来风险。
  - 只有在 Apple 接受新身份后才会覆盖本地 Keychain，优先保留已有或导入的 SideStore `.sideconf` 身份。

### 2. 代码、界面与构建改动

- **内置修复版 `SideSign`**：将 `SideStore/SideSign`（`752d1ef602`）应用 `SideSign.patch` 后内置到 `Dependencies/SideSign`，并更新 `GetMoreRam.xcodeproj/project.pbxproj` 与 `Package.resolved`，改为引用本地 Swift Package。
- **接入自动重试与取消逻辑**：更新 `GetMoreRam/Shared.swift` 与 `GetMoreRam/LoginViewModel.swift`，接入 `SignInFailover` 多服务器/多身份重试、即时取消中断及详细的调试日志输出。
- **优化设置与登录界面**：更新 `GetMoreRam/SettingsView.swift`，在登录弹窗中显示当前重试次数和状态提示，并在 **Anisette Server Settings** 中新增 **Reset to Defaults** 按钮；从服务器拉取 `client_info` 时自动规范化 `<macOS;...>` 字符串。
- **调整 GitHub Actions 自动构建**：更新 `.github/workflows/build.yml`，在打包前自动运行 `SideSign` 单元测试并校验最终二进制已链接 `SignInFailover`；由于 GitHub 官方 `macos-26` / `xcode-27` ARM64 托管池排队拥堵，已切换至 `macos-15-intel` + Xcode 26.3 自动构建并发布 `GetMoreRam.ipa`。

## 致谢与说明

- [hugeBlack/GetMoreRam](https://github.com/hugeBlack/GetMoreRam) — 原项目。
- [SideStore/SideSign](https://github.com/SideStore/SideSign) — 提供 SideSign 核心库。
- Stossy11 — 提供最初的 StosSign 集成。
- [itzzArshad/livecontainer-sidestore-fix](https://github.com/itzzArshad/livecontainer-sidestore-fix) — 提供 SideStore / SideSign 登录修复补丁参考。
- [BariStore](https://github.com/barismd/BariStore) 贡献者 — 提供登录重试策略（MIT 协议，见 `LICENSE-BariStore`）。

> 本仓库为非官方修改版，与原项目、SideStore、LiveContainer 及 BariStore 团队无关；各组件均保留其原有开源协议。
