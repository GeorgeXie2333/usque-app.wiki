# 快速开始

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start) · **简体中文**

本教程适用于 Usque v0.4.1。建议先完成普通 WARP 连接，再尝试其他功能。

> **从 v0.4.0 或更早版本升级？** 请先[备份旧版安装、用户数据和系统保护的凭据](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN#升级前先备份)。首次启动会将配置迁移到 schema 31，旧版无法读取。仅导出 `config.json` 无法完整恢复。

## 1. 下载并安装

1. 打开 [v0.4.1 下载页面](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1)，展开页面中的 **Assets**（下载文件）。
2. 选择适合设备的文件：
   - 在 **Windows** 上，大多数普通 64 位电脑选择名称含 windows-x64-v2 的 EXE；ARM 电脑选择 windows-arm64 EXE。手动安装请选择 EXE，MSI 由应用内更新使用。
   - 在 **Mac** 上，Apple 芯片选择 macos-arm64 DMG，Intel 芯片选择 macos-x86_64 DMG。可通过苹果菜单的“关于本机”查看芯片。
   - 在 **Linux** 上，Ubuntu／Debian 通常选择 deb，Fedora 通常选择 rpm；也可选 AppImage。先阅读 [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN)。
   - 在 **Android 或 Android TV** 上，选择适合设备的 APK；不确定时选 android-universal APK。
3. 安装前按[安装说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#verify-before-installing)核对下载文件和签名。核对不一致时不要安装。
4. 打开下载的文件，按系统提示安装。Windows 需要管理员许可；Android 可能询问是否允许浏览器或文件管理器安装应用。Mac 的详细步骤见 [Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN)。

## 2. 设置 WARP 账号

1. 打开 Usque，阅读并确认初次使用的提示。
2. 注册个人版 WARP 账号，有许可证密钥时可一并填写。如果已有来自可信来源的账号文件，选择 **导入 config.json**。[迁移 WARP 账号](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer-zh-CN)
3. 如果设置中断，先使用页面提供的**检查结果**或**继续使用已保存账号**，再决定是否重试。不要连续重复注册。
4. 完成后可从**配置 → 账号管理**查看或管理账号。一次连接使用一个 WARP 账号。

导出的 `config.json` 以明文保存单个账号的凭据，请妥善保管。

## 3. 选择让应用如何联网

打开**代理**，检查需要的开关：

- 在 **Windows 或 Linux** 上，从 **本机流量** 开启 **虚拟网卡**，让设备流量按你的设置使用连接。
- 在 **Android** 上，从 **本机流量** 开启 **VPN**。首次连接时系统会询问是否允许，授权可能断开另一个 VPN。
- **Mac** 可以在首次引导或 **设置 → macOS 后台服务** 中安装服务，再开启 **虚拟网卡** 使用系统级 VPN。要用系统代理，请同时开启 **HTTP 代理** 和 **系统代理**。[Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN)
- 如果只想让个别应用使用连接，开启对应的 **SOCKS5 代理**或 **HTTP 代理**，再到该应用的网络设置中填写地址。默认地址分别是 127.0.0.1:1080 和 127.0.0.1:8080；如果你改过端口，请使用实际监听的地址和端口。尚未提交的修改需点击**应用修改**。

本地代理只影响使用它的应用。所有开关都关闭时，Usque 即使显示已连接，也不会为应用提供联网入口。

Android 可让所有应用使用 VPN，也可仅代理或绕过选中的应用。启用系统的 **屏蔽未使用 VPN 的所有连接** 后，VPN 以外的应用将无法联网。[选择哪些 Android 应用使用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)

## 4. 连接并检查

1. 回到**首页**，点击**连接**，等待显示**已连接**。
2. 使用 VPN 的设备上，打开包含在 VPN 内的浏览器，访问一个平时可以打开的网站。
3. 仅使用本地代理时，先在浏览器或其他应用中设置代理，再从该应用打开网站。
4. 在首页或连接详情中查看出口 IP 和国家，这些信息来自 Cloudflare。如果浏览器使用的地址不同，请检查代理、分应用设置和直连规则。

能打开网站只说明这次请求成功，不代表所有应用、所有网络请求或断网保护都已验证。

## 5. 接下来

- [在首页选择出口](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit-zh-CN)，切换国家或使用链式代理。已连接时切换会立即重连。
- [让指定 Windows 程序在本次 VPN 连接中直连](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing-zh-CN)。
- 想记住不同的连接选择？试试[场景](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes-zh-CN)。
- 想测试 WARP 端点并在首页切换？打开[端点订阅](https://github.com/GeorgeXie2333/usque-app/wiki/Endpoint-subscriptions-zh-CN)。
- 想在 WARP 之后使用 Proton VPN？可[登录 Proton](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN) 或[导入 Proton 配置](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)。
- 连接失败或设置没有生效？查看[常见问题与升级](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。

首次使用时保留自动设置即可。如有需要，可调整**设置 → 高级网络设置 → MASQUE 多路复用连接数**：默认是 1，可设置为 1 至 8；修改后点击**应用修改**，当前连接会重新连接。更多连接可能占用更多资源，也不保证速度更快，不确定时保持默认值。
